# Rate limiting in Orders

## Behavior

The Orders service applies a Resilience4j rate limiter to order creation at
`POST /api/v1/orders`. Before calling `OrderService.create`, the controller attempts to acquire a
permit. If no permit is available, the endpoint returns HTTP `429 Too Many Requests` and does not
create the order. Other order endpoints are not limited by this configuration.

The current default is **10 permits per one-second refresh period**, with a zero-second wait timeout.
A request that cannot acquire a permit immediately is rejected. The values can be changed through
`ORDER_RATE_LIMIT`, `ORDER_RATE_REFRESH_PERIOD`, and `ORDER_RATE_TIMEOUT`, or their corresponding
settings in `application.yml`.

The limiter is local to one Orders service process. Running multiple instances gives each instance
its own quota, so the total allowed rate can be higher than the configured per-instance rate. This
implementation is not a shared, user-specific quota.

## Implementation

`RateLimiterConfiguration` constructs a named Resilience4j limiter from the application settings.
`OrderController.create` checks `acquirePermission()` before calling the order service and returns
`429` when the limiter denies the request.

The Orders Maven project includes `resilience4j-ratelimiter`. The configuration test checks the
configured period and permit count and confirms that the next request is denied after the permits
are consumed. The controller test checks that a denied request returns `429` without invoking the
order service.

## Load test

The JMeter plan at [POST - create order.jmx](POST%20-%20create%20order.jmx) sends 40 order creation
requests with 20 threads and two iterations each. With the default limit, requests exceeding the
available permits during the refresh period should receive HTTP `429`. The plan demonstrates local
rate limiting; it is not a benchmark of production capacity.

<p align="center">
  <img src="resouces/rate-limiter-logs.png" alt="JMeter and service output showing rate-limited order requests">
</p>

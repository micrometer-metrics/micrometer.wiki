Below is a list of nice-to-have enhancements to Boot 2.0 / Spring 5.0.

* Ability to retrieve templated URI from `ClientHttpRequestInterceptor`. Backported to earlier versions of `spring-web` with AOP.
* Corollary to `HandlerMethod` for Webflux annotation-based programming model and the ability to retrieve it via an interceptor.
* Method to intercept `@Scheduled` tasks in order to instrument them with timings. 
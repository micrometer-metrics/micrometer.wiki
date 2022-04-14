## ~~New module micrometer-binders~~

~~We have introduced a new module that contains all of the instrumentation maintained by the Micrometer team. Code in this module has been copied from `micrometer-core`. The corresponding classes in `micrometer-core` have been marked as deprecated. Add a dependency on `micrometer-binders` and update any imports in your code to use the classes in micrometer-binders to get rid of deprecation warnings.~~

~~This change is in preparation of removing the deprecated classes in micrometer-core in 2.0.~~
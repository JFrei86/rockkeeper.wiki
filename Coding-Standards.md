## Naming Conventions

* Classes, variables and methods should have descriptive and specific names.
* Use camel case (i.e. `appName`, `getAppName()`), except for constants, which should be all caps and delineated by underscores: `APP_NAME`.

## Android Specifics

* Majority of resources should be defined in XML and referenced in Java using `R.[resource_type].[resource_name]` and in XML using `@[resource_type]/[resource_name]`. Example: define string `appName` in `strings.xml`, reference in Java using `R.string.appName`, and in XML using `@string/appName`. This convention should be applied to strings, styles, common dimensions, and any other reusable resources.
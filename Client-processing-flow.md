This page describes how to use the deltaforge-client-starter as a library in your application.

## Prerequisites
* Your application needs to make use of Spring Boot.
* You need to add the `deltaforge-client-starter` module to your dependencies. The autoconfiguration of the module will instantiate all the beans for you. (As of now there are no jar artifacts published yet.)
* You need to add the deltaforge properties to your application.yml.
  * As an example you can have a look into the `application-integration.yml` in `deltaforge-client-starter/src/test/resources`
  * It is implied that if you want to manage multiple repositories with one DeltaforgeClient bean that they are managed by the same Deltaforge server. If this is not the case, you need to configure multiple Deltaforge clients. If you don't know how to do this please search how to use multiple Spring datasources as this is a very similar issue and vastly documented.

## Repository initialization
* Fetch an instance of `DeltaforgeClient` via dependency injection
* If the repository is new call the `addRepository` method and give it the name and the path to the original sourcefiles.
  * Adding a repository will create a new directory named after the repository under the configured root directory, where the initial baseline tag, the current tag and all downloaded patches will be stored.
* If the repository already exists, you can load it via `loadRepository` and the name as parameter

## Repository checkout
* Checkout the latest tag of a channel with `checkoutLatest` and the initialized repository and the channel name as parameter
* Checkout a specific tag with `checkoutTag` and the initialized repository and the tag name as parameter
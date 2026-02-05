This is an example app for implementing module federation for micro-frontend apps

Module Federation: independent apps agreeing to share and consume code at runtime.

Instead of one big bundled app, you have multiple separately built apps that can expose and import modules from each other on demand - like a loose alliance rather than a monolith.

One app has a module federation section in its webpack config which exposes a given module

another app also has a module federation section in its webpack config and it will make use of a remote property which indicates the location of that remote app which is exposing some properties for consumption
# module-federation-webpack

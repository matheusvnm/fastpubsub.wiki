# FastPubSub Versions

The idea of FastPubSub is to allow the developer to push its system to production as fast as possible. That is why it has several embedeed features. We try to keep the test coverage as high as possible (>90% is the goal). However its development is still moving quickly.


New features are added frequently, bugs are fixed regularly, and the code is still continuously improving.
That's why the current versions are still `0.x.x`, this reflects that each version could potentially have breaking changes. Just like FastAPI, FastPubSub follows the [Semantic Versioning](https://semver.org/) conventions.

You can (and should) create production application with FastPubSub considering the actual version. However, make sure to pay some extra attentions when it comes to the topics we describe below.


### Pin your FastPubSub version

The first thing you should do is to "pin" the version of FastPubSub you are using to the specific latest version that you know works correctly for your application. For example, let's say you are using version 0.4.0 in your app. You could statically pin the library version or use a safe range, so that you can get bug fixes and safety improvements.

```shell
# Static pin, you will only accept the exact version of the library
fastpubsub==0.4.0

# This meanas that you would use the versions 0.4.0 or above, but less than 0.5.0.
# It will avoid breaking changes but will get all patches and fixes (e.g., 0.4.1, 0.4.2).
fastpubsub>=0.4.0,<0.5.0 
```

If you use any other tool to manage your installations, like `uv`, `poetry`, `pipenv`, or others, they all have a way that you can use to define specific versions for your packages. 

Following the Semantic Versioning conventions, any version below `1.0.0` could potentially add breaking changes. Hance, while the framework is on version `0.x.x`, any minor change can add/change features that will break the public contracts. That is why you should pin you application as close to the version you are currently using as possible (e.g., `fastpubsub>=0.3.0,<0.4.0`). 


### Upgrading FastPubSub: Always test you code

We guess it is not needed to say how important is to have a suite of unit and integration tests automated for your project, right? This is specially important when it comes to upgrading the version of libraries. 

By having tests, you can safely upgrade the `fastpubsub` version for a more recent one, and make sure that all your code is working correctly by running your tests. If everything works smoothly than you can pin fastpubsub dependency version to a more recent one.


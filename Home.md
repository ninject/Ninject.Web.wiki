## Introduction

### Simple Wire-Up

At the most basic, Injection in a WebForm app can be done within the App_Start folder in the `NinjectWebCommon.RegisterServices` method. It should look something like this:

    private static void RegisterServices(IKernel kernel)
    {
        kernel.Bind<ISomeService>().To<SomeService>().InRequestScope();
    }  

## Binaries
* Current release: [http://code.google.com/p/ninject2/downloads/list?q=Ninject.Web](http://code.google.com/p/ninject2/downloads/list?q=Ninject.Web)
* Latest build: https://teamcity.bbv.ch/viewLog.html?buildTypeId=bt35&buildId=lastSuccessful&tab=artifacts
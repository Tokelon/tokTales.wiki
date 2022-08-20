# Launching the engine

To run the engine, a few things must happen:

1. Platform dependent components must be initialized
2. Engine components must be set up
3. The engine must be started and the application logic must run

## 1. Initializing platform dependent components

Platform dependent logic such as window creation on Desktop and Activity creation on Android must run before the engine can be started.
This logic is not part of the engine lifecycle and is handled externally.
In general, it is handled by an [IEngineLauncher](#IEngineLauncher), which is first configured and then used to launch the application, including the starting and stopping of the engine.

```java
// Example: Manually launching on Android ({[TODO]insert link to example})
new AndroidLauncherFactory()
    .createDefaultLauncherBuilder(getApplicationContext())
    .build()
    .launch(DefaultAdapter.class);
```

For better easy of use and compatibility it is recommended to use the platform dependent application classes [IEngineApplication](), which can be customized by extending them and overriding the relevant methods.

-> Link to application classes

```java
// Example: Using an application implementation to launch on Desktop
public static void main(String[] args) throws EngineException {
    // The main method only needs to run the application
    new DefaultApplication().run(args);
}
```

## 2. Setting up the engine

Customizing engine components and behavior is done using an [IEngineSetup](#IEngineSetup) implementation. Simply extend one of the default implementations and configure it's setup steps as needed.

-> Link to engine setup classes

-> Example of adding a setup step?

```java
// Example: 
IEngineSetup setup = new DesktopEngineSetup();
setup.getSteps().insertStep("CustomSetupStep", new CustomSetupStep());

defaultLauncher.launchWithSetup(DefaultAdapter.class, setup);
```

In addition to manual setup, dependency injection can be used to control which components are used. This is done using a custom [IInjectConfig]().

Multiple inject configs can be merged and the final config that is passed to the engine is called a master inject config.

There are multiple master inject configs that target different engine modules and platforms.

-> Master inject configs

-> Example of extending an inject config?

```java
IHierarchicalInjectConfig injectConfig = new MasterDesktopInjectConfig()
        .extend(new CustomInjectModule());

getLauncherFactory().createDefaultLauncherBuilder()
        .withInjectConfig(injectConfig)
        .build()
        .launch(DefaultAdapter.class);
```

The result of the engine setup is the [IEngineContext](), which contains the global components of the engine, as well as of the application (referred to as game).

## 3. Application logic

The main entry points for the application are in [IGameAdapter]().
This is where the application lifecycle inside the engine is managed.
It contains the initial creation logic for the application.

After the engine has been started, control is given to the gamestates.
The initial [IGameState]() can be created and set in the game adapter.

Controlling gamestates is done through the [IGameStateControl]().

-> Example of creating and setting the initial gamestate

```java
IGameStateControl stateControl = engineContext.getGame().getStateControl();

stateControl.addState("DefaultGamestate", defaultGamestate);
stateControl.changeState("DefaultGamestate");
```

The gamestate is responsible for a particular part in the application.



Each platform requires it's own inject config
Each engine module has it's own inject config, which are further customized for each platform


Besides the game adapter, further application logic lies in the gamestates.

In addition, the initial gamestate can be

By implementing it you can add any creation logic 

Simply implement it and 

The central point where the application is integrated into the engine

this.makeDefaultGameAdapter(), this.makeDefaultEngineSetup()

### IGameAdapter

### IGameState





To run the engine, the following steps must be taken:

1. Platform dependent initialization
2. Engine setup
3. Application entry point configuration

## Initializing platform dependent logic

### [IEngineLauncher](https://tokelon.github.io/tokTales-docs/api-docs/release/javadoc/com/tokelon/toktales/core/engine/IEngineLauncher.html)

An engine launcher initializes platform dependent logic and configures components that execute before the engine has started.

There are default launcher implemented and usually it's not necessary to create your own.

### IEngineLooper

Runs the main application loop, including processing input events, rendering graphics and updating the state.

## Setting up the engine

### IEngineSetup

Runs all operations needed to prepare the engine for running.
Setup execution steps can be added and removed dynamically.

There are default setups implemented and you can configure them with setup steps. Create your own if you need more control over the engine setup.

### IInjectConfig

Contains the configuration for the dependency injection.
Supports multiple modules and injector creation.

There are platform-dependent implementations that you can extend if you wish to use dependency injection.

## Creating the application entry point

This is where the application logic starts.

### IGameAdapter

The main application component that receives engine events.

## Desktop Platform

### IWindowContext

Only use if:
- Need a IWindowContext
- Need to set custom property for the context like IINputDriver

## Android Platform

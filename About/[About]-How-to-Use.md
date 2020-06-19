<!--- Remember to adjust for README and WIKI --->
## Installation

Add the package repository to your root project **build.gradle**.

```gradle
allprojects {
    repositories {
        jcenter()
    }
}
```

Add the respective dependency to your subproject **build.gradle**.

### Core

```gradle
dependencies {
    implementation 'com.tokelon.toktales:tokTales-core-library:0.1.0'
}
```

### Desktop

```gradle
dependencies {
    implementation 'com.tokelon.toktales:tokTales-desktop-library:0.1.0'
}
```

### Android

```gradle
dependencies {
    implementation 'com.tokelon.toktales:tokTales-android-library:0.1.0'
}
```

### Modules

See [About Modules]([About]-Modules]).

## Building

The build system used is **[Gradle](https://docs.gradle.org/current/userguide/userguide.html)**.

### Prerequisites

- An internet connection for downloading Gradle and project dependencies
- **[Java Development Kit](https://jdk.java.net/)** version 8 or higher for running Gradle
- **[Android SDK](https://developer.android.com/studio)** when building Android projects

### Building a project

To build a project, navigate into the project directory and use the Gradle Wrapper to execute the `build` task.  
For example, to download and build the **tokTales-helloworld** project, run the following in a shell (Windows).

    git clone https://github.com/Tokelon/tokTales-demos.git
    cd tokTales-helloworld
    .\gradlew build

### Targeting a specific platform

If a project supports multiple platforms, you can choose to target a single platform by specifying a subproject path in the Gradle Wrapper command. This will cause only subprojects required for that platform to be built.  
For example, to build the **tokTales-helloworld** project for the Desktop platform, run the following in a shell (Windows).

    cd tokTales-helloworld
    .\gradlew :tokTales-helloworld-desktop:build

This can be useful since you are not required to have the tools for all platforms installed when you only need a specific one.

## Running

To run a project, you need to build the subprojects that are required for the platform you are targeting.  
See [Building Prerequisites](#prerequisites) for general requirements on building.

### Desktop

To run a project on the Desktop platform, use the Gradle Wrapper to execute the `run` task.  
For example, to run the **tokTales-helloworld** project on Desktop, run the following in a shell (Windows).

    cd tokTales-helloworld
    .\gradlew :tokTales-helloworld-desktop:run

Note that the `run` task will cause the project to be build if it was not built already.

### Android

To run a project on the Android platform, use the Android SDK tools or manually install the APK file, generated during the build, on the target device.

Welcome to the TooManyEvents wiki!

# Setup

### Step 1: build.gradle

In your `repositories` block, make sure you have **jitpack**:
```groovy
maven { url 'https://jitpack.io' }
```

Then in your `dependencies` put:
```groovy
modImplementation "com.github.fabric-community:TooManyEvents:${project.tme_version}"
include "com.github.fabric-community:TooManyEvents:${project.tme_version}"
```

The second line is technically optional, but recommended, as it means players will not need to download the TooManyEvents jar themselves when they use your mod.

### Step 2: gradle.properties

In your gradle.properties, add the line:
```
events_version=1.1.0
```
(replace 1.1.0 with whatever the latest TooManyEvents release for your minecraft version is)

**Now you should have TooManyEvents set up and ready to go! Just run your IDE-specific gradle setup!**
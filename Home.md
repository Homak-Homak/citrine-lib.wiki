# Overview

**Citrine** is a library containing various utilities that we've written or reused over time, including:
- Networked and local screenshake
- Networked and local screen flash
- Simple rendering utilities
- Simple (yet expansive) particle utilities
- Item behavior interfaces
- Supporter system
- Unclearable effects
- Tick scheduling & Time conversions
- ...and other general utilities.

This library is mainly designed to be an all-in-one utility library

# Setup Guide
To use Citrine in your mod, add it as you would any other dependency.
```
repositories {
	maven {
		url = "https://api.modrinth.com/maven"
	}
}

dependencies {
	// Add this.
	modImplementation "maven.modrinth:citrine:${project.citrine_ver}"
}
```

# Documented Features:
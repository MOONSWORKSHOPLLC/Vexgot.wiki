VexGot Public API (Java)

### Documentation

Java documentation can be found in the code.

### GitHub Issues

GitHub issues should only be used to report bugs. Everything else should be in GitHub discussions.

### Usage

You can use this API as a dependency via the public Vexcty maven repo.
#### Vexcty Maven Repo

```xml


		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>


	<dependency>
	    <groupId>com.github.somerandomguythatneedshelp</groupId>
	    <artifactId>VexGot</artifactId>
	    <version>LATEST</version>
	</dependency>
```

This repo can also be used with Gradle.

```gradle
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
    
   	dependencies {
	        implementation 'com.github.somerandomguythatneedshelp:VexGot:LATEST'
	} 
```
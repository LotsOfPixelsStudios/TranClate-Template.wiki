# Gradle

To add TranClate to the project you need to add a authentication file to you're local (home) gradle directory:

## `~/.gradle/env-timoliacreative.local.gradle.kts`

|Field|decription|Type|
|-----|----------|----|
|maven_repo_url|the url to reposilite|url|
|maven_repo_user| the user to login with|string|
|maven_repo_pw| the password to login with|string|

set the fields in the file:
```kotlin
project.extra.set("maven_repo_url", <url>)
project.extra.set("maven_repo_user", <user>)
project.extra.set("maven_repo_pw", <pw>)
```


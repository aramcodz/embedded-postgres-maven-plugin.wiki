Welcome to the embedded-postgres-maven-plugin wiki!

# FAQ

1. **the plugin is not found in the maven repository. This is the error I am getting while compiling.**
`Could not resolve dependencies for project com.smartmonkee.maven:embedded-postgres-maven-plugin:maven-plugin:0.1.0: Failure to find com.smartmonkee:postgresql-embedded-lib:jar:1.0.0`
**In which maven repository can I find a compiled version of this plugin?**

As of 8/2017, no compiled version of the embedded-postgres-maven-plugin has been added to a public maven repository (such as [Maven Central](https://search.maven.org/)). You may wish to compile the plugin and add it to your own private software repository such as an internal Artifactory Repo.

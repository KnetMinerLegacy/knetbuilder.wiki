There are two ways to run/debug ONDEX code from Eclipse (other IDEs should be similar to what we're going to describe here): one is by starting an ONDEX application (or Maven tests) from out of Eclipse, using the line commands and the Java debugger protocol, the other is by starting an application (or a JUnit test) from within Eclipse, using run/debug configuration.


## Setting

I assume you have the [M2E Eclipse plug-in for Maven](http://www.eclipse.org/m2e/) and that you used it to import the ONDEX-Related projects you are interesed in by:

1. Clone from [GitHub](https://github.com/Rothamsted/ondex-knet-builder) to your local directory.
1. Eclipse -> File -> Import -> Existing Maven Projects -> <the directory you cloned>
  1. In the last step there, we recommend to select all (ie, Maven main project and sub-modules), to put everything under a working set (there are many modules, better to keep things tidy), to resolve namespace projects (advanced options) and to use a 'name template' like 'knet::[artifactId]', to assign Eclipse names consistently and avoid clashes with other projects (e.g., other KNetMiner versions/copies)

## Debugging command line executions


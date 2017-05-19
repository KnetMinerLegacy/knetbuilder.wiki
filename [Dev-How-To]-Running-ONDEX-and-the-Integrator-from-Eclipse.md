There are two ways to run/debug ONDEX code from Eclipse (other IDEs should be similar to what we're going to describe here): one is by starting an ONDEX application (or Maven tests) from out of Eclipse, using the line commands and the [Java debugger protocol](http://docs.oracle.com/javase/1.5.0/docs/guide/jpda/jdwp-spec.html), the other is by starting an application (or a JUnit test) from within Eclipse, using run/debug configuration.


## Setting

I assume you have the [M2E Eclipse plug-in for Maven](http://www.eclipse.org/m2e/) and that you used it to import the ONDEX-Related projects you are interesed in by:

1. Clone from [GitHub](https://github.com/Rothamsted/ondex-knet-builder) to your local directory. From now on, `ondex-knet-builder` will refer to the directory where you put this clone.
1. Eclipse -> File -> Import -> Existing Maven Projects -> <the directory you cloned>
  1. In the last step there, we recommend to select all (ie, Maven main project and sub-modules), to put everything under a working set (there are many modules, better to keep things tidy), to resolve namespace projects (advanced options) and to use a 'name template' like 'knet::[artifactId]', to assign Eclipse names consistently and avoid clashes with other projects (e.g., other KNetMiner versions/copies)



## Debugging command line executions

### ONDEX

1. Build ONDEX from the command line. The cleanest way to do so is to `cd` to the root folder corresponding to the repository cloned above (e.g. `$HOME/ondex-knet-builder`) and issue `mvn clean install`.
  1. A quicker way is: `cd` into `installer` and run `mvn clean install` from there. However, this will pick dependencies from your [local Maven repository](https://maven.apache.org/settings.html) and, if not found there, from our [ONDEX repositories](http://ondex.rothamsted.ac.uk/nexus) and other external repositories.
1. Once you have ONDEX built, `cd ondex-knet-builder/installer/target` and unzip the `.zip` that you should have in this directory.
1. Once done, you should have an ONDEX distribution in target/ondex, `runme.sh` should be able to launch it and point to the config, plugins and other files in this distribution. To start debugging it, change the last line in `runme.sh`, the one that has the `java` command, this way:
```bash
java -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005 \
     -Xmx$MEMORY -Dondex.dir=$DATA -Dovtk.dir=$OVTK_DATA -Dplugin.scan.lib=false -classpath $CLASSPATH \
     net.sourceforge.ondex.ovtk2.Main
```
and then run `./runme.sh`. You will see that the JVM stops, it has started a debugger server, which is waiting for a connection from a client supporting the Java debugger protocol. This will be Eclipse and the protocol accepts commands like "let's go ahead", "set a breakpoint here", "run one line ahead only". You'll be able to send in these commands from Eclipse, the usual graphical way.
1. In Eclipse select Run -> Debug Configurations... -> Java Remote Application. Create a new item like 'ONDEX Remote', set `knet::launcher` as project, set the 5005 connection port. In the source section of this panel, add any projects that you need to debug and for which you need that this configuration is able to see the source code (e.g., if you're debugging a plug-in, add that plug-in there). This is not used to manage dependencies (tha is already being done by the JVM you launched at the previous step), but it's used by Eclipse to show you source files when the debugger tells it things like 'I'm stopped at this point'.
1. Click on Run. You should see things moving on on the shell window. If you select the 'Debug Perspective' in Eclipse, you should see processes and threads that Eclipse sees running. You can stop them, single-step, set breakpoints etc, as usually.


### Debug from another host/server.

The approach above is very general. You can repeat the described steps with any Java application, you can run any kind of application, including, for instance, a Tomcat Server, and you can even run an application from computer different than your work station (where Eclipse usually is). Because often you access external hosts/servers via ssh, the only additional step for such a scenario is that you initiate your ssh connection from your personal computer with a [port forwarding](https://help.ubuntu.com/community/SSH/OpenSSH/PortForwarding) option like: `-L 5005:localhost:5005`.

### ONDEX Workflow

Basically, it's the same trick as above. Once you've built KNetBuilder, the command-line workflow is available in `ondex-knet-builder/ondex-mini/target/*.zip`, the `.zip` is unflattened to `ondex-mini/`.

### ONDEX Integrator

TODO: I don't know how to run the integrator alone, outside of ONDEX. Once we know this, it's the same trick as above.


## Starting ONDEX from Eclipse


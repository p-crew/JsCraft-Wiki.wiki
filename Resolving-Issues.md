On this page, you'll find common issues and how you can solve them. If you've found an issue not on here, be sure to report it and I'll try my best to fix it.

***

## Crashes
### java.lang.IllegalStateException at net.bytebuddy.agent.ByteBuddyAgent.install(ByteBuddyAgent.java:268)
This crash is caused by a Java version that is not a development kit being set. Make sure that you set the Java version for your Forge profile and that it is a JDK (you can find a compatible one [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)).

### net.minecraftforge.fml.common.LoaderException: java.lang.ClassNotFoundException: com.pcr3w.jscraft.core.JsCraft
This crash is caused by a too old Java version being used - please make sure that it is at least Java SE 1.8.
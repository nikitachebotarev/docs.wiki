### JIT (just-in-time)
* Each time when the app is run, it dynamically translates a part of the Dalvik bytecode into machine code. As the execution progresses, more bytecode is compiled and cached. Since JIT compiles only a part of the code, it has a smaller memory footprint and uses less physical space on the device.
### AOT (ahead-of-time)
* During the app’s installation phase, it statically translates the DEX bytecode into machine code and stores in the device’s storage. This is a one-time event which happens when the app is installed on the device. With no need for JIT compilation, the code executes much faster.
### Pipelines
* JVM (java -> javac -> .class -> [JVM: classloader -> Java Runtime System -> NativeOS])
* Dalvik (.java -> javac -> .class -> dex compiler -> .dex -> dexopt -> .0dex -> [DVM: classloader -> Dalvik Runtime System -> NativeOS])
* ART (.java -> javac -> .class -> dex compiler -> .dex -> dexopt -> .0dex -> dex2aot -> .elf -> ART)

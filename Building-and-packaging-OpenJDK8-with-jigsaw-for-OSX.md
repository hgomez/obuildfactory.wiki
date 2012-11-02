
Some pre-requisites are required to build [OpenJDK8 with jigsaw](http://hg.openjdk.java.net/jigsaw/jigsaw) on **OSX**.

### XCode

Install XCode 4.5.x on Mountain Lion or XCode 4.4 on Lion with **Command Line Tools** installed 

xcode should be activated via xcode-select

    sudo xcode-select -switch /Applications/Xcode.app/Contents/Developer

### git and mercurial (hg)

You could find them on [Brew](http://mxcl.github.com/homebrew/) or [MacPorts](http://www.macports.org) sites.

### Ruby

Ruby 1.9 have issues in build so you should be sure Ruby 1.8 is used. If you're using rbenv, you could use :

    rbenv local system

### X11

X11 is required for building so it should installed on Lion.

Mountain Lion didn't provide it anymore but hopefully [XQuartz](http://xquartz.macosforge.org) could be used.
Note, XQuartz forgot to install X11 include in correct location so fix it with symlink

    sudo ln -s /usr/X11/include/X11 /usr/include/X11

### Java 7

Java 7 should be installed, you could use Oracle Java7 or [OpenJDK7](https://github.com/hgomez/obuildfactory/wiki/Building-and-Packaging-OpenJDK7-for-OSX) built from OBuildfactory :-)

# Prepare environment

For example, you want to build OpenJDKs in openjdkathome directory under your home directory.

    mkdir ~/openjdkathome
    cd ~/openjdkathome
    git clone https://github.com/hgomez/obuildfactory.git

# Building OpenJDK

Building is activated by **XBUILD** env var set to true

    cd ~/openjdkathome
    XBUILD=true ./obuildfactory/openjdk8-jigsaw/macosx/standalone-job.sh

After some minutes you should see this logs :
    
    -- Build times ----------
    Target all_product_build
    Start 2012-11-02 05:21:18
    End   2012-11-02 05:37:26
    00:00:00 bdb
    00:00:15 corba
    00:00:25 hotspot
    00:00:04 jaxp
    00:00:06 jaxws
    00:15:12 jdk
    00:00:06 langtools
    00:16:08 TOTAL
    -------------------------
    openjdk version "1.8.0-b48"
    OpenJDK Runtime Environment (build 1.8.0-b48-20121102)
    OpenJDK 64-Bit Server VM (build 24.0-b16, mixed mode)
    openjdk version "1.8.0-b48"
    OpenJDK Runtime Environment (build 1.8.0-b48-20121102)
    OpenJDK 64-Bit Server VM (build 24.0-b16, mixed mode)

You'll find JDK/JRE tarballs under **OBF_DROP_DIR/openjdk8-jigsaw**

    ls -l OBF_DROP_DIR/openjdk8-jigsaw
    total 364240
    -rw-r--r--@ 1 henri  staff  45463942  2 nov 05:38 OpenJDK-OSX-1.8-jigsaw-x86_64-jdk-b48-20121102.dmg
    -rw-r--r--@ 1 henri  staff  56200876  2 nov 05:39 OpenJDK-OSX-1.8-jigsaw-x86_64-jre-b48-20121102.dmg
    -rw-r--r--  1 henri  staff  49141031  2 nov 05:38 j2re-bundle-x86_64-b48-20121102.tar.bz2
    -rw-r--r--  1 henri  staff  35677433  2 nov 05:37 j2sdk-bundle-x86_64-b48-20121102.tar.bz2

## Images tarballs

Images tarballs could be used like any others Unix Java, ie :

    mbp-rico:openjdkathome henri$ tar xvfj OBF_DROP_DIR/openjdk8-jigsaw/j2sdk-image-x86_64-b48-20121102.tar.bz2
    x j2sdk-image/
    x j2sdk-image/ASSEMBLY_EXCEPTION
    x j2sdk-image/bin/
    x j2sdk-image/demo/
    x j2sdk-image/include/
    x j2sdk-image/jre/
    x j2sdk-image/lib/
    x j2sdk-image/LICENSE
    x j2sdk-image/man/
    ...
    x j2sdk-image/bin/tnameserv
    x j2sdk-image/bin/unpack200
    x j2sdk-image/bin/wsgen
    x j2sdk-image/bin/wsimport
    x j2sdk-image/bin/xjc

    mbp-rico:openjdkathome henri$ ./j2sdk-image/bin/java -version
    openjdk version "1.8.0-b48"
    OpenJDK Runtime Environment (build 1.8.0-b48-20121102)
    OpenJDK 64-Bit Server VM (build 24.0-b16, mixed mode)

## Bundle tarballs

Bundle tarballs are designed for OSX integration and should be installed under **/Library/Java/JavaVirtualMachines**

    mbp-rico:openjdkathome henri$ tar xvfj OBF_DROP_DIR/openjdk8-jigsaw/j2sdk-bundle-x86_64-b48-20121102.tar.bz2
    x jdk1.8.0.jdk/
    x jdk1.8.0.jdk/Contents/
    x jdk1.8.0.jdk/Contents/Home/
    ...
    x jdk1.8.0.jdk/Contents/Home/lib/modules/jdk.jta/8-ea/info
    x jdk1.8.0.jdk/Contents/Home/lib/modules/jdk.jre/8-ea/
    x jdk1.8.0.jdk/Contents/Home/lib/modules/jdk.jre/8-ea/index
    x jdk1.8.0.jdk/Contents/Home/lib/modules/jdk.jre/8-ea/info
    x jdk1.8.0.jdk/Contents/Home/lib/modules/jdk.jndi/8-ea/
    ...
    x jdk1.8.0.jdk/Contents/Home/bin/wsgen
    x jdk1.8.0.jdk/Contents/Home/bin/wsimport
    x jdk1.8.0.jdk/Contents/Home/bin/xjc

Set **JAVA_HOME** to test it :

    mbp-rico:openjdkathome henri$ export JAVA_HOME=`pwd`/jdk1.8.0.jdk/Contents/Home
    mbp-rico:openjdkathome henri$ java -version
    openjdk version "1.8.0-b48"
    OpenJDK Runtime Environment (build 1.8.0-b48-20121102)
    OpenJDK 64-Bit Server VM (build 24.0-b16, mixed mode)

# Packaging OpenJDK

Packaging is activated by **XPACKAGE** env var set to true

    cd ~/openjdkathome
    XBUILD=true XPACKAGE=true ./obuildfactory/openjdk8-jigsaw/macosx/standalone-job.sh

DMG files are located under **OBF_DROP_DIR/openjdk8-jigsaw**

OpenJDK8 with Jigsaw will be installed under **/Library/Java/JavaVirtualMachines/1.8.0-jigsaw.jdk**

To test newly installed OpenJDK, set **JAVA_HOME**

    export JAVA_HOME=/Library/Java/JavaVirtualMachines/1.8.0-jigsaw.jdk/Contents/Home
    mbp-rico:openjdkathome henri$ java -version
    openjdk version "1.8.0-b48"
    OpenJDK Runtime Environment (build 1.8.0-b48-20121102)
    OpenJDK 64-Bit Server VM (build 24.0-b16, mixed mode)

# Potential issues

# Debug mode

OpenJDK could be built with debug mode, called **fast-debug**. 

In this mode JVM will provide much more informations via flags like **-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly**

To active debug mode, set XDEBUG to true ie :

    cd ~/openjdkathome
    XDEBUG=true XBUILD=true XPACKAGE=true ./obuildfactory/openjdk8-jigsaw/macosx/standalone-job.sh

Debug Tarballs, DMGs and bundle dir will contains fastdebug :

    -rw-r--r--@ 1 henri  staff  73115450 2 nov 06:09 OpenJDK-OSX-1.8-jigsaw-fastdebug-x86_64-jdk-b48-20121102.dmg
    -rw-r--r--@ 1 henri  staff    260314 2 nov 06:09 OpenJDK-OSX-1.8-jigsaw-fastdebug-x86_64-jre-b48-20121102.dmg
    -rw-r--r--  1 henri  staff  30743316 2 nov 06:08 j2re-bundle-fastdebug-x86_64-b48-20121102.bz2
    -rw-r--r--  1 henri  staff  63394792 2 nov 06:08 j2sdk-bundle-fastdebug-x86_64-b48-20121102.tar.bz2

Debug packages install names also include fastdebug, allowing to install release and debug packages at same time :

    /Library/Java/JavaVirtualMachines/1.8.0-jigsaw.jdk/
    /Library/Java/JavaVirtualMachines/1.8.0-jigsaw.jre/
    /Library/Java/JavaVirtualMachines/1.8.0-jigsaw-fastdebug.jdk/
    /Library/Java/JavaVirtualMachines/1.8.0-jigsaw-fastdebug.jre/


# Clean vs Incremental build 

By default, build are performed in incremental mode, ie only updated code is recompiled, reducing overall build time. 

But experience in OpenJDK show that weird things happens sometimes and it's better to start from scratch and perform a clean build.

To activate clean mode, use **XCLEAN** env var ie :

    cd ~/openjdkathome
    XCLEAN=true XBUILD=true XPACKAGE=true ./obuildfactory/openjdk8-jigsaw/macosx/standalone-job.sh

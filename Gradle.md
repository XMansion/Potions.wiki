#Gradle#
##Setting up gradle##
To set up **gradle**, downlaod it from [Gradle Website](https://gradle.org/)
Pre req for gradle is **JAVA**
Check your version and make sure you have the correct version of java (Refer the gradle installation guide if in doubt)
User the following commands to unzip the file you just downloaded.
What we are doing here is unzipping the contents to /usr/local/gradle and then adding this to **GRADLE_HOME** env variable.
And adding **GRADLE_HOME** back to **PATH**
Since we want this config to persit we are saving it to **bash_profile**.

    unzip ~/Downloads/gradle-3.1-all.zip -d /usr/local/gradle/ &&\
    
    echo '# Adding Gradle to system path
    export GRADLE_HOME=/usr/local/gradle/gradle-3.1
    PATH=$GRADLE_HOME/bin:$PATH
    export PATH
    export GRADLE_OPTS="-Dorg.gradle.daemon=true"' >> ~/.bash_profile &&\
    source ~/.bash_profile

for zsh just source bash_profile in .zshrc

## Gradle Daemon##
> org.gradle.daemon=true

The above line directs gradle to run in daemon mode. This drastically reduces the build time for our applications
However downside will be a process running for gradle to latch onto whenever a build is requested (Not a downside actually, you are running too many processes already)

Refer [this link](https://docs.gradle.org/current/userguide/gradle_daemon.html) for more details on daemons
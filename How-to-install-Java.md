# On linux (for example: Ubuntu):
  - Open terminal:
  <img src="https://raw.githubusercontent.com/AndusDEV/MojangStatus/c2c326831518d14567b86b69aef607d15263b33a/images-wiki/terminal.png" width="130" heigth="130">

  - Check if you have Java with command:
    `java -version`
    ### If you have Java you will see message like this:

      > openjdk version "11.0.7" 2020-04-14\
        OpenJDK Runtime Environment (build 11.0.7+10-post-Ubuntu-2ubuntu218.04)\
        OpenJDK 64-Bit Server VM (build 11.0.7+10-post-Ubuntu-2ubuntu218.04, mixed mode, sharing)

    ### Else if you don't have Java installed you will see this message:
      > Command 'java' not found, but can be installed with:\
        \
        apt install default-jre\
        apt install openjdk-11-jre-headless\
        apt install openjdk-8-jre-headless

      When you install one of those try again the `java -version` command

      The output should look like [that one](#if-you-have-java-you-will-see-message-like-this) above
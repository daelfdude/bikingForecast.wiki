In priority order (until I decide to use trello/jira/etc)

1. infrastructure
   1. **create github project** 
   1. have aws infrastructure to deploy to
      * use techlunch.us?
      * **choose initial aws price point**
        * type: EC2: t2.micro $59/year
        * CentOS AMI:    ami-7152330e    CentOS Atomic Host 7 x86_64 HVM EBS ENA 1804_01
      * provision via terraform/docker
        * tf 
          * example: https://github.com/terraform-providers/terraform-provider-aws/tree/master/examples/eip
          * **create learning example manually**
          * create real tf config
        * docker
          * **create learning example**
            * jre (11?)
            * use gradle
            * shell script which invokes jre
          * create real docker image 
            * have build.gradle generate it?
            * jre (11?)
            * app jar
            * shell script which runs app
   1. sonarcloud.io
      * configure to match day job?
      * https://sonarcloud.io/projects
      * `plugins {
           id "org.sonarqube" version "2.6"
         }`
      * `./gradlew sonarqube -Dsonar.organization=daelfdude-github -Dsonar.host.url=https://sonarcloud.io -Dsonar.login=< get from creds>`
   1. (this is minimal needed to start coding)
   1. concourse/drone?
      * automate deploy
      * automate sonarqube analysis
      * hosted on the same aws server as the app?
2. code
   1. use jdk10
   1. spring boot + tomcat = embeddable war file?
   1. deploy minimalist embedded war file to aws and ensure all is well
   1. build demo rest service which returns static reply for demo service
   1. build initial amazon skill 'demo' which hits static reply service
   1. build 'today' service
      1. hit weatherunderground
         * initially (forever?) assume my zipcode
         * caching (to prevent spending $$$)
            * in memory
            * determine how long forecast is valid for
         * factor in 
            * afternoon weather
            * wind
            * temp
            * rain
            * 5:30 - sundown
      1. hit google calendar
         * oauth?
         * initially (forever?) assume my calendar
         * look for conflicts (yay/nay)
         * then list conflicts?
      1. build 'tomorrow' service
      1. build 'day of week' service
      1. build 'full week' service
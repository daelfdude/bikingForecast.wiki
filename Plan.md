In priority order (until I decide to use trello/jira/etc)

1. infrastructure
   1. **create github project** 
   1. **have aws infrastructure to deploy to**
      * **use techlunch.us?**
      * **choose initial aws price point**
        * **type: EC2: t2.micro $59/year**
        * **CentOS AMI:    ami-7152330e    CentOS Atomic Host 7 x86_64 HVM EBS ENA 1804_01**
      * **prove out provisioning via terraform/docker**
        1. **create learning tf example**
            * **example: https://github.com/terraform-providers/terraform-provider-aws/tree/master/examples/eip**
        1. **create learning docker example**
            * **jre (11?)**
            * **use gradle**
            * **shell script which invokes jre**
        1. **deploy docker container housing some example micronaut jar to aws via tf**
   1. **sonarcloud.io**
      * **configure connection to sonarcloud.io** : https://sonarcloud.io/dashboard?id=daelfdude_bikingForecast
   1. stub out java project
      * **stub java code**
      * **configure sq**
      * **configure jacoco coverage**
      * **how to safely store sq creds?**
      * configure something to listen on a port
        1. choose micronaut?:  https://www.e4developer.com/2018/06/02/the-rise-of-java-microframeworks/
        1. bring in needed dependencies: https://github.com/micronaut-projects/micronaut-examples/blob/master/hello-world-java/build.gradle
        1. create simple rest service
        1. build jar/war
   1. flesh out the tf/docker provisioning 
      * create real tf config
      * create real docker image including app jar/war
1. code
   1. use jdk11
   1. spring boot + tomcat = embeddable war file?
   1. deploy minimalist embedded war file to aws and ensure all is well
   1. build demo rest service which returns static reply for demo service
   1. build initial amazon skill 'demo' which hits static reply service
   1. How to inject secrets into app to keep them private
   1. Do I need security between skill & Lambda?  between Lambda and micronaut app?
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
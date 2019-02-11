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
   1. **stub out java project**
      * **stub java code**
      * **configure sq**
      * **configure jacoco coverage**
      * **how to safely store sq creds?**
      * **configure something to listen on a port**
        1. **chose micronaut**
        1. **used micronaut cli**
        1. **create simple rest service**
        1. **build jar/war**
      * **update to jdk11**
      * **introduce integration tests**
        1. **add dir**
        1. **include execution**
        1. **include jacoco results in sq**
      * **setup code quality reports**
        1. **OWASP reports**
        1. **stale dep reports**
        1. **gradle lint**
        1. **deps listing**
   1. flesh out the tf/docker provisioning for backend
      * **create real docker image including app jar/war**
      * create real tf config
   1. stub out amazon skill
      * how to deploy
        * does it need separate jar?
        * tf to deploy?
1. code items to remember
   1. Do I want/need security between skill/Lambda and micronaut app?
   1. How to inject secrets into app to keep them private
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
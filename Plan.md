In priority order (until I decide to use trello/jira/etc)

1. infrastructure
   1. **create github project**
   1. have aws infrastructure to deploy to
      * use techlunch.us?
      * type
         * EC2: t2.micro $59/year
            * minimal AMI, just support docker
         * ECS: deploy docker container to EC2
            * https://aws.amazon.com/getting-started/tutorials/deploy-docker-containers/
            * fargate is expensive > $400 / year if running constantly
            * an example of scripting the AWS/ECS stuff via terraform
               * https://www.slideshare.net/brikis98/an-intro-to-docker-terraform-and-amazon-ecs
               * not fargate because it defines t2.micro on slide 73
               * code: https://github.com/brikis98/infrastructure-as-code-talk
               * try this, leave it run for a day and see the cost?
                  * would be the t2.micro cost (above) + elb
   1. have manual way to build docker image to 'deploy' to aws 'server'
   1. have sonarqube instance running
      * configure to match day job?
      * running gradle locally to feed it
      * hosted on the same aws server as the app?
   1. (this is minimal needed to start coding)
   1. concourse/drone?
      * automate deploy
      * automate sonarqube analysis
      * hosted on the same aws server as the app?
2. code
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
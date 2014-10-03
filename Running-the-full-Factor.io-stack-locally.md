This document explains how to run the full Factor.io stack locally.

The full Factor.io Core stack requires just two services, the Factor.io Server and the Factor.io Connector. The Factor.io Connector hosts all the integrations, while the Factor.io Server is the runtime for your workflows. In addition to these two services you will also need your directory with the workflows.

# 1. Install Factor.io Server

    gem install factor
    
# 2. Get your working directory
    
    git clone git@github.com:factor-io/example-workflows
    
# 3. Get the Factor.io Connector Server
        
    git clone git@github.com:factor-io/connector

# 4. Start the Factor.io Connector

    cd connector
    bundle exec rackup

# 5. Update your connectors.yml
In the example-workflows project there is a connectors.yml file which looks something like this

    ---
    bitballoon: wss://open-connectors.factor.io/v0.4/bitballoon
    bitbucket: wss://open-connectors.factor.io/v0.4/bitbucket
    github: wss://open-connectors.factor.io/v0.4/github
    heroku: wss://open-connectors.factor.io/v0.4/heroku
    hipchat: wss://open-connectors.factor.io/v0.4/hipchat
    middleman: wss://open-connectors.factor.io/v0.4/middlemanb
    ssh: wss://open-connectors.factor.io/v0.4/ssh
    timer: wss://open-connectors.factor.io/v0.4/timer
    web: wss://open-connectors.factor.io/v0.4/web
    
    
As you can see, this references `wss://open-connectors.factor.io/v0.4/`. That server happens to be running the Factor.io Connector as-is with SSL support. In step 4 you started this same server locally. As such, you'll need to update all of these.

Change

    wss://open-connectors.factor.io/v0.4/*

to
  
    ws://localhost:9292/v0.4/*
    
Make sure to use `ws` instead of `wss`, as locally it will not be running with SSL.

# 6.  Run your workflows with Factor.io Server

    cd example-workflows
    factor s
    

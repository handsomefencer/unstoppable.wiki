**Mise en place**

Your project files will live in a folder somewhere in your path. You don't need to call this folder 'project', your backend app 'backend,' or your frontend app 'frontend' -- but project, backend, and frontend are what we'll be calling our project, backend, and frontend here.

Let's get started: 

    $ gem install roro
    $ roro generate

**./mise** 

Your project now has a folder called mise. Short for [Mise en place](https://en.wikipedia.org/wiki/Mise_en_place) -- a French term that "...refers to the setup required before cooking, and is often used in professional kitchens to refer to organizing and arranging the ingredients..." -- your mise is where you keep the different scripts and environment files your project needs:
    
    $ pwd
    /home/../project

    $ ls
    mise

If you'd prefer a different name for your mise:

    $ roro generate -m different_name

**./mise**

Your mise folder has folders called 'containers', 'env', 'keys', and 'scripts':

    $ ls mise
    containers env keys mise.roro scripts  
  
**./mise/containers** 

Your mise/containers folder has a sub-folder for each container, service, pod, and app in your project: 
    
    $ ls mise/containers
    backend database frontend

If you have a different set of containers, services, pods or apps than backend and frontend such as maria_db, nginx, pistil, and stamen:

    $ roro generate -c mariadb nginx pistil stamen
    $ ls mise/containers
    mariadb nginx pistil stamen

**./mise/env**

Your mise/env folder holds project-level environment files intended to hold environment variables shared among one or more containers:
  
    $ ls mise/env
    base.env  ci.env  development.env  production.env staging.env test.env

If you have a different set of environments or sub-environments like dev, staging, production, and test.localhost:

    $ roro generate -e dev staging production test.localhost
    $ ls mise/env
    dev.env production.env staging.env test.localhost.env

**./mise/containers/database/env**

Each of your containers has an env directory of its own for container-specific environment variables for each environment to override project-level ones:
    
    $ ls mise/containers/database/env 
    base.env  ci.env  development.env  production.env staging.env test.env
    
**./mise/keys**

Your mise/keys folder holds keys for obfuscating and exposing different environments: 
    
    $ ls mise/keys 
    base.key  ci.key  development.key  production.key staging.key test.key

If you have an sub-environment like mise/env/test.localhost.env, the test.key will be used for it.

**./mise/scripts**

Your mise/scripts folder holds project-level scripts and each container holds container-specific scripts: 
    
    $ ls -a mise/scripts 
    . .. .keep

    $ ls -a mise/containerrs/database/scripts 
    . .. .keep

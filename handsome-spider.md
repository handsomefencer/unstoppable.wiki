# Creating Adventures

There's no limit to the adventures you can write. The only dependency is Docker. Here are a few concepts to look at before getting started:

**Adventure** -- A developer follows your adventure on the command line with ```$ roro rollon```. Then she makes a series of choices to help you determine her intent, accepts or overrides configuration variables according to her taste, and waits while her story spins out. The result is a set of folders and files she can use to develop, deploy, or just mess around with.

_How do I write an adventure?_

**Adventure Stack** -- You don't write an adventure, you write an adventure stack, which is a directory with other directories and files inside. A stack defines an Adventure implicitly from its directory structure and explicitly from its files. A simple adventure might be stacked from one YAML file; a complicated one might be stacked from a series of YAML files in a deeply nested directory. 

_How do I write a stack?_

Your stack  nested deeply nested  and which A valid stack defines an Adventure implicitly from its structure and explicitly from its files. 

 and   Once spun from a valid stack by a spider, a developer can start her adventure on the command line. Once she finishes making choices in her adventure, command line and makes a series of choices to generate a set of folders and files   

**Validator** -- Ensures a stack's organization, nesting, syntax, and commands will be interpreted correctly by the Spider.

**Spider** -- Crawls down and traverses a stack, inferring from its structure and reading from its files to spin an Adventure. 





The adventure is built , infers from its directory structure, and reads from its YAML files to create an adventure and prompt a user to choose her path through it, resulting in a set of generated files she can use develop, package, or deploy just about any piece of software.   

A valid stack defines a developer adventure implicitly with its structure and explicitly with the YAML files nested within. 

a . When written according to a set of Handsome conventions, the stack defines an adventure implicitly organization implies an adventure path and the stack files.
, validates it, and then builds a developer adventure explicitly from its directory structure as well as implicitly from YAML files nested within to create a set of configuration files, otherwise known as an adventure, 

With the capabilties of Handsome Spider, authors create nested directories and YAML files to describe possible configuration options.
Users can then select a configuration appropriate to the user's needs with confidence that the system with all its dependencies will work as expected.

## Directories-as-Configuration

A root directory is provided to the Spider.
Each sub-directory from the root represents a possible / selectable configuration option.
Multiple sub-directories of a parent represent branching configuration options.

The following example shows a directory structure with a number of branching options:

```
rails
├── 6.1.4
│   ├── maria10
│   ├── postgres14
│   └── sqlite3
├── 6.2
│   ├── maria10
│   ├── postgres14
│   └── sqlite3
└── 7.0.0-beta
    ├── maria10
    ├── postgres14
    └── sqlite3
```

A user selecting "Rails" from the above would have three options to select - "6.1.4", "6.2" and "7.0.0-beta". A user who selects "6.1.4" would have three options to select - "maria10", "postgres14" and "sqlite3".

Any directory can host a YAML file which specifies configuration option aliases and defaults, environment variables, directives (templates to copy or directories to make), and system commands. Any directory can also hold a sub-directory called "resources" which isn't crawled by the Spider. The resources directory can hold any number of files and sub-directories, and is intended for template and documentation storage.

## Configuration Validation

Each complete configuration path can embody a number of configuration options and resources. The intention of the example above might be to assemble a number of Docker images and a docker-compose file. The Spider will crawl the directory structure and validate that required options are present and valid (and that optional configuration options are valid). If the assembled configuration is valid according to Handsome Spider, the Spider may assemble the configuration and return it to the user. If a configuration includes commands to execute in addition to assembling the configuration, the Spider will execute the commands using the assembled configuration.

Each configuration, with all its resources (templates, options, etc.) is deterministically unique and, when validated, carries a hash value. Any change in a configuration will result in a different hash value. A configuration that is unchanged will not need to be validated but any change in a configuration is signaled by the changed hash and triggers a validation process. In this way, Handsome Spider keeps complex builds from falling into disrepair or neglect from lack of option support.

the user is mostly interested in the product, the built output of the Spider. The Spider also is the tool that registers a config, validates / builds it, and certifies it for handsomeness

the way I see it all working together is that the thing I called "Spider" is the heart of your Handsome service.  It exists as a gem for the convenience mostly of the author.  The author writes out their stories and Spider assembles the docker or kube files, etc.  The config directory is the "configuration as code" that gets checked in at Handsome / Github.  A user who wants to select a given configuration can do so via the gem, but can also do so via the Handsome website, where things are "certified Handsome"

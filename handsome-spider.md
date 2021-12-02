# The Handsome Spider

Handsome Spider crawls directories, pulling configuration data implicitly and directly from the directory structure as well as from YAML files withing the directories.
The end result of a Handsome Spider crawl is a discrete set of configuration files and environment variables for a path / set of configuration choices.
This allows for a very flexible and powerful configuration system that can be used to build Docker images, Kubernetes deployments, etc.
Each configuration path can be version locked and validated against a set of known configuration files.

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

### Rules:
- ignored:
  - folders:
    - must be named one of templates, test, or reference
  - files:
    - must have extension of .keep or .gitkeep
- story_file:
  - must have extension in %w[yml yaml]
- story:
  - must have child story file like story.yml
  - will not have itineraries
- inflection: Treated as a choice a user must take
  - must have more than one child folder
  - will not have ignored folders
  - will not have child inflection.yml
- stack: 
  - must have child stack.yml
  - must have inflections
  - all child .yml files will be layered


plots:
  one: one.yml
  two: two.yml
  three: three.yml

stack:
  first:
    rails
    django
    wordpress
  second:
  third:




stack

# Writing Adventures

There's no limit to the size and complexity of your adventure. The only 
things you need to know are how to write YAML files and a few Thor commands; 
the only dependency is Docker. Before you get started, here are a few terms and 
conventions you'll need to know

**Adventure Stack** -- A stack is a directory or folder with child stacks, 
folders, stories and files. A stack can live at the
same level as other stacks in its adventure or deeply nested
inside another. The way your stack is organized with (c)hoices, (i)nflections 
and (s)tories dictates what 
the published adventure will look like:

```
└ .../python                            (c)
  └ versions                            (i)
    └ v3_10                             (c)
      v3_10.yml                         (s)
    └ v3_9                              (c)
      v3_9.yml                          (s)
    └ v3_8                              (c)
      v3_8.yml                          (s)
  └ django                              (c)
    └ templates                        
      └ stage_one                    
        Dockerfile
        docker-compose.yml
    └ test                        
      └ stage_one                    
        └ stage_dummy                    
        stage_test.rb

    └ versions                          (i)
       └ v3_2_9                         (c)
         v3_2_9.yml                     (s)
       └ v3_1_13                        (c)
         v3_1_13.yml                    (s)
    django.yml                          (s)
  └ databases                           (i)
    └ postgres                          (c)
     └ versions                         (i)
      └ v14_1                           (c)
        v14_1.yml                       (s)
      └ v13_5                           (c)
        v13_5.yml                       (s)
      postgres.yml                      (s)
    └ maria                             (c)
     └ versions                         (i)
      └ v10_7                           (c)
        v10_7.yml                       (s)
      └ v10_6                           (c)
        v10_6.yml                       (c)
     maria.yml                          (s)
  python.yml                            (s)
```
A file with a .yml extension is a **story**. Stacks with matching 
stories are choicesy is a 
**choice**; one without is an **inflection**. .
**Templates** -- Any folders and files inside a folder named templates are 
ignored until publishing time.
**Test** -- Any folders and files inside a folder named test are ignored 
until tests are run.
A stack **inflection** -- A stack with no matching story.
**Choice** --


**Choice** A choice is a stack with a matching story 
treated 
as an inflection. 
  When Roro sees an inflection stack, it knows to ask the adventurer which 
  choice stack to follow.
* A
* the  and 
used to construct a list of choices. A stack with  .  and 
used to genereate questions
inflectionsstructure while 
folderand are 
used to construct questions. . 
_How do I write an adventure stack?_

**Adventure Stack Writer** -- You write a new stack with ```$ roro generate:stack```. After you decide on a name and where it will live, Roro will generate your stack and a matching story YAML file. Your stack will have a 'templates' folder with a stage folder inside, and a 'test' folder with a 'stage_dummy' folder and a stage_test.rb file inside. 



_How do I know my adventure stack will work?_

**Adventure Validator** -- Ensures a stack's organization, nesting, syntax, and commands will be interpreted correctly by the Spider.

**Spider** -- Crawls down and traverses a stack, inferring from its structure and reading from its files to spin an Adventure. 



**Adventure** -- A developer follows your adventure on the command line with ```$ roro rollon```, makes a series of choices to determine her intent, accepts or overrides configuration variables according to her taste, and waits while her story spins out. The result is a set of folders and files she can use to develop, deploy, or just mess around with.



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



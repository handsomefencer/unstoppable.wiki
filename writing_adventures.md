# Writing an Adventure
_____
Adventures can be simple or sophisticated; there's no limit to their size and, thus, no limit to the fun people can have following them. All you need to know to write one are some adventure terms and conventions, and a few [Thor](https://github.com/rails/thor) commands.

## Stacks 
A stack is a folder with one or more folders or files nested deeply inside. A stack can live at the same level or nested deeply inside other stacks. Here's a stack we might write for people interested in building an app with one of today's popular python frameworks to follow:

```
# .../parent/stack/path
└ python                              (c)hoice matches python.yml below
  └ frameworks                        (i)
    └ django                          (c)hoice matches django.yml below
      └ compatible_databases          (i)
        └ postgres                    (c)hoice matches postgres.yml below
          └ versions                  (i)
            └ v14_1                   (c)hoice matches v14_1.yml below
              v14_1.yml               (s)tory matches v14_1 above
            └ v13_5                   (c)
              v13_5.yml               (s)
          postgres.yml                (s)tory matches postgres above
        └ mariadb                     (c)
          └ versions                  (i)
            └ v10_7                   (c)
              v10_7.yml               (s)
            └ v10_6                   (c)
              v10_6.yml               (c)
          maria.yml                   (s)
      └ versions                      (i)
        └ v3_2_9                      (t)
          └ templates                        
            └ stage_one                    
              Dockerfile                  
              docker-compose.yml          
          └ test                          
            └ stage_one                    
              └ stage_dummy                    
              stage_test.rb
          v3_2_9.yml                  (s)
        └ v3_1_13                     (c)
          v3_1_13.yml                 (s)
      django.yml                      (s)tory matches django above
    └ flask                           (c)
      flask.yml                       (s)
  └ versions                          (i)
    └ v3_10                           (c)
      v3_10.yml                       (s)
    └ v3_9                            (c)
      v3_9.yml                        (s)
    └ v3_8                            (c)
      v3_8.yml                        (s)
  python.yml                          (s)tory matches python above
```

## Inflections, choices and stories
Expanding on the legend:

* Stack files with .yml extensions are **stories**.
* Stack folders *with* matching stories are **choices**.
* Stack folders *without* matching stories are **inflections**. 

Applying these rules we see two inflection stacks inside the python stack:

1) python/frameworks 
2) python/versions

Inside the frameworks inflection stack we see two choice stacks:

1) python/frameworks/django
2) python/frameworks/flask

Inside the django and flask stacks we see matching stories:

1) python/frameworks/django/django.yml
2) python/frameworks/flask/flask.yml

And inside each story we see a preface:

```yaml 
# python/frameworks/django/django.yml 

preface: Django is a high-level Python web framework that encourages...
```

The publisher builds a prompt from the names of the python stack the 
frameworks inflection stack, a set of choices from the 
choice stacks, and explanatory text for each of the choices from the values 
of the prefaces in the corresponding choice stories:

```sh
Please choose from these python frameworks:

(1) django
    Django is a high-level Python web framework that encourages rapid 
    development and clean, pragmatic design. Built by experienced developers, 
    it takes care of much of the hassle of web development, so you can focus 
    on writing your app without needing to reinvent the wheel. It’s free and 
    open source.

(2) flask
    Flask is a lightweight WSGI web application framework. It is designed 
    to make getting started quick and easy, with the ability to scale up to
    complex applications. It began as a simple wrapper around Werkzeug and
    Jinja and has become one of the most popular Python web application
    frameworks.

 Choices: [1 2]
```

If our adventurer chooses django, the publisher fans into the django stack and 
looks for inflections, then finds 'compatible_databases' and builds:

```sh
Please choose from these django compatible databases:

(1) postgres
    PostgreSQL is a powerful, open source object-relational database system
    with over 30 years of active development that has earned it a strong 
    reputation for reliability, feature robustness, and performance.

(2) mariadb
    MariaDB Server is one of the most popular open source relational 
    databases. It’s made by the original developers of MySQL and guaranteed 
    to stay open source. It is part of most cloud offerings and the default
    in most Linux distributions.

 Choices: [1 2]
```

If she chooses mariadb the publisher fans into the maria stack and looks for 
inflections, then finds 'versions' and builds:

```sh
Please choose from these mariadb versions:

(1) v10_7

(2) v10_6

 Choices: [1 2]
```

If she chooses v10_7 the publisher fans into the v10_7 stack and finds no 
inflections, then fans out to 'versions' under django:

```sh
Please choose from these django versions:

(1) v3_1_13

(2) v3_2_9

 Choices: [1 2]
```

If she chooses v3_2_9 the publisher fans into the v3_2_9 stack and finds no 
inflections, then fans out to 'versions' under python:

```sh
Please choose from these python versions:

(1) v3_10

(2) v3_9

(3) v3_8

 Choices: [1 2 3]
```

If she chooses v3_8 there are no more inflections to fan into or out to, and 
the publisher sets her itinerary.

## Itinerary 
An itinerary is a collection of stories. In addition to the preface keys 
there are :env and :action keys.  


If she chooses v3_8 there are no more inflections to fan in or out to, and so 
the publisher knows the follower has chosen this itinerary:

* python/frameworks/django/compatible_databases/mariadb/versions/v10_7.yml
* python/frameworks/django/versions/v3_2_9.yml
* python/versions/v3_8.yml




**Adventure Stack Writer** -- You write a new stack with ```$ roro generate:stack```. After you decide on a name and where it will live, Roro will generate your stack and a matching story YAML file. Your stack will have a 'templates' folder with a stage folder inside, and a 'test' folder with a 'stage_dummy' folder and a stage_test.rb file inside.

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



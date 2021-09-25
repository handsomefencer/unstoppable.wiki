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
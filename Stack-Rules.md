### Rules:
- ignored:
  - folders:
    - must be in %w[templates test reference]
    files:
      - must be in %w[.keep .gitkeep]
  story_file:
    - must have extension in %w[yml yaml]
  story:
    - must have child story file like story.yml
    - will not have itineraries
  inflection:
    - must have more than one child folder
    - will not have ignored folders
    - will not have child inflection.yml
  stack:
    - must have child stack.yml
    - must have inflections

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
gender-guesser Ruby API

## Ruby virtual environment install

1. Ruby's "venv" feature. Install ruby gem in current directory. Firstly use bundle to initialize the project
```
bundle config set --local path 'vendor/bundle'

bundle init  # inititialize project and create "Gemfile"
```

2. Add dependency to created Gemfile (create by ` bundle init `) just behand `# gem "rails"` line. Such as ` gem 'gender_guess', '>= 0.0.1' `

3. Run install command install all gem

```
bundle install
```
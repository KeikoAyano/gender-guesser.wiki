gender-guesser Ruby API

## Ruby virtual environment install

Thanks for https://www.reddit.com/r/ruby/comments/1swj2b4/comment/oifywtt/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button.

1. Ruby's "venv" feature. Install ruby gem in current directory.  Firstly use bundle to initialize the project.
```
bundle config set --local path 'vendor/bundle'

bundle init  # inititialize project and create "Gemfile"
```

2. Add dependency to created Gemfile (create by ` bundle init `) just behand `# gem "rails"` line. Such as ` gem 'gender_guess', '>= 0.0.1' `

3. Run install command install all gem

```
bundle install
```

4. Run Ruby script via bundle
```
bundle exec ruby ./script.rb
```

## Get Start

Create ` GenderGuessor::Detector ` object with initializer. Then call the method ` obj.get_names() ` to get the gender. Gender canbe either Male(mostly Male) or Female(Mostly Female) or none(andy/androgynous, unknown).

## Note

Ruby install location **should not contain path**
# frozen_string_literal: true

source "https://rubygems.org"

gemspec

gem "rails", "~> 7.2.0"
gem "octokit", ">= 4.0"
gem "importmap-rails"
gem "stimulus-rails"

group :development, :test do
  gem "puma"
  gem "sqlite3"
  gem "pg"
  gem "rake"
  gem "dotenv"
  # Rails < 8.1 test runner is incompatible with minitest 6
  gem "minitest", "< 6"
  gem "standard"
  gem "appraisal"
  gem "better_errors"
  gem "binding_of_caller"
  gem "sprockets-rails"
end

group :test do
  gem "capybara"
  gem "selenium-webdriver"
end

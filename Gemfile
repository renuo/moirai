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

  gem "solid_queue"
  gem "mission_control-jobs"
end

group :test do
  # Chrome 158+ breaks reset! in capybara 3.40.0 (teamcapybara/capybara#2865); use the release once 3.41 is out
  gem "capybara", github: "teamcapybara/capybara", ref: "2171fc39b83c8711bd7d9db84785e729f4c5f466"
  gem "selenium-webdriver"
end

# frozen_string_literal: true

source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '3.4.13'

gem 'bootsnap', '>= 1.1.0', require: false
# Reduces boot times through caching; required in config/boot.rb
gem 'connection_pool'
gem 'csv'
gem 'down', '~> 6.1'
gem 'faraday', '~> 2.16'
gem 'faraday-net_http_persistent', '~> 2.3'
gem 'friendly_id', '~> 5.7'
gem 'jbuilder', '~> 2.15'
gem 'net-http-persistent', '>= 4.0'
gem 'noid-rails', '~> 3.3'
gem 'pg', '>= 0.18', '< 2.0'
# Use postgresql as the database for Active Record
gem 'puma', '~> 8.1.5'
# Use Puma as the app server
gem 'rack-cors'
# Use Rack CORS for handling Cross-Origin Resource Sharing (CORS), making cross-origin AJAX possible
gem 'rails', '~> 8.1.4.1'
# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem 'redis', '>= 5.4.1'
gem 'rsolr', '~> 3.0'
gem 'rswag-api', '~> 2.17'

group :development, :test do
  gem 'capistrano', '~> 3.19.2', require: false
  gem 'capistrano-rails', '~> 1.7', require: false
  gem 'capistrano-rvm'
  gem 'debug', platforms: %i(mri windows)
  gem 'dotenv-rails', '~> 3.2'
  gem 'factory_bot_rails', '~> 6.5'
  gem 'faker', '~> 3.8'
  gem 'rspec-rails', '~> 8.1'
  gem 'rswag-specs', '~> 2.17'
  gem 'rubocop', '~> 1.93.0', require: false
  gem 'rubocop-factory_bot', '~> 2.28.0', require: false
  gem 'rubocop-performance', '~> 1.27.0', require: false
  gem 'rubocop-rails', '~> 2.38.0', require: false
  gem 'rubocop-rspec', '~> 3.11', require: false
  gem 'rubocop-rspec_rails', '~> 2.33.0', require: false
end

group :development do
  gem 'listen'
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem 'web-console'
end

group :test do
  gem 'coveralls_reborn', require: false
  gem 'database_cleaner-active_record', '>= 2.2'
  gem 'rails-controller-testing'
  gem 'shoulda-matchers', '~> 8.0'
  gem 'simplecov', require: false
  gem 'vcr', '~> 6.4'
  gem 'webmock', '~> 4.4'
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: [:windows, :jruby]

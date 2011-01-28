Below follows a brief tutorial in deploying Adhearsion applications using Capistrano. At some point in the future, this will become a part of Adhearsion's app generators.

## Prerequisites
1. A user on the server specifically for your app
2. Ruby installed via RVM for that user
3. An rvm gemset for your application
4. The following gems installed in that gemset: Adhearsion, Capistrano, i18n
5. Capistrano, railsless-deploy and rvm installed on your development machine

## Setup steps
1. Copy the below code to yourahnapp/Capfile.
2. Replace "ahntestapp" with your application name, "example.com" with your server's domain/IP and configure your repository settings.
3. Commit your ahn app to a git repo if you havn't already, and push to your repo URL.
4. Run `cap deploy:setup` from your development machine to setup your application directory structure on the remote server.
5. Run `cap deploy` from your development machine to deploy to your server and restart adhearsion.

## Capfile

    $:.unshift(File.expand_path('./lib', ENV['rvm_path']))
    require 'rubygems'
    require 'railsless-deploy'
    require 'rvm/capistrano'

    default_run_options[:pty] = true

    set :application, "ahntestapp"     # Change this to the name of your app
    set :deploy_to, "/home/#{application}"
    set :user, "#{application}"
    set :use_sudo, false
    role :app, "example.com"           # Change this to where your app should run

    set :repository, "git://github.com/...." # Change this to where your app lives
    set :scm, :git
    set :deploy_via, :export # :remote_cache
    set :branch, "master"

    set :rvm_ruby_string, "ruby-1.8.7@#{application}"
    set :rvm_type, :user

    namespace :deploy do
      after "deploy:update", "deploy:restart"

      task :finalize_update do
        run "chmod -R g+w #{release_path}"
        run "rm -rf #{release_path}/log && ln -s #{deploy_to}/shared/log #{release_path}/log"
      end

      task :restart, :roles => :app do
        run "ahnctl stop #{release_path} --pid-file=#{deploy_to}/shared/pids/adhearsion.pid"
        run "ahnctl start #{release_path} --pid-file=#{deploy_to}/shared/pids/adhearsion.pid"
      end

      after "deploy:setup", "deploy:setup_shared_dirs"

      task :setup_shared_dirs, :roles => :app do
        run "mkdir #{deploy_to}/shared/pids"
        run "mkdir #{deploy_to}/shared/log"
      end
    end
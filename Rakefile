require 'bundler/gem_tasks'

task :test do
  $LOAD_PATH.unshift('lib', 'test')
  require './test/disposable_mail_tests.rb'
end

task default: :test

namespace :disposable_mail do
  desc "outputs the current disposable domains"
  task :update do
    # Update submodule
    system("cd data/disposable-email-domains; git pull")

    # Parse list
    data_path = 'data/disposable-email-domains/'
    blocklist_path = File.join(data_path, 'disposable_email_blocklist.conf')
    allowlist_path = File.join(data_path, 'allowlist.conf')

    blocklist = File.readlines(blocklist_path).map(&:strip)
    allowlist = File.readlines(allowlist_path).map(&:strip)
    final_list = blocklist - allowlist

    new_list = final_list.sort.to_s.gsub(",", ",\n     ")
    new_list = new_list.sub("]", "\n    ]")
    new_list = new_list.sub("[", "[\n      ")

    # Rewrite the ruby file
    ruby = File.read("lib/disposable_mail/disposable.rb")
    ruby.sub!(/\[.+?\]/m, new_list)
    File.write("lib/disposable_mail/disposable.rb", ruby)
  end
end

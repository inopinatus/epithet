# frozen_string_literal: true

require 'bundler/setup'
require 'bundler/gem_tasks'
require 'rake/testtask'

Rake::TestTask.new do |t|
  t.libs << 'lib'
  t.libs << 'test'
  t.test_files = FileList['test/**/*_test.rb']
  t.warning = true
end

require_relative 'tasks/rdoc_generator'
require 'rdoc/task'

RDoc::Task.new do |rdoc|
  rdoc.rdoc_files.include('README.md', 'CHANGELOG.md', 'SECURITY.md', 'lib/**/*.rb')
  rdoc.main = 'README.md'
  rdoc.rdoc_dir = 'doc'
  rdoc.generator = 'epithet'
  rdoc.title = 'Epithet RDoc'
  rdoc.markup = 'markdown'
  rdoc.options << '--show-hash'
  rdoc.options << '--copy-files' << 'tasks/README_md.html'
end

task default: :test

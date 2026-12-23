# frozen_string_literal: true

require "bundler/gem_tasks"
require "rspec/core/rake_task"
require "rubocop/rake_task"

RSpec::Core::RakeTask.new(:spec)
RuboCop::RakeTask.new(:rubocop)

desc "Run every check CI runs: RuboCop, then the unit tests (changes no files)"
task check: %i[rubocop spec]

desc "Run RuboCop only"
task lint: :rubocop

desc "Auto-correct RuboCop offenses"
task fmt: "rubocop:autocorrect"

task default: %i[rubocop spec]

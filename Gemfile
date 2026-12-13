# frozen_string_literal: true

source "https://gem.coop"

kettle_dev_dev = ENV.fetch("KETTLE_DEV_DEV", "false")
kettle_dev_local = kettle_dev_dev.match?(/\A(?:true|1|yes|on|enabled)\z/i) || !kettle_dev_dev.match?(/\A(?:false|0|no|off|disabled)?\z/i)

# Local-path runs resolve sibling sources; keep them in their own lockfile so the
# release Gemfile.lock never flips between modes (kettle-dev/kettle-family#145).
lockfile "Gemfile.local.lock" if kettle_dev_local

if kettle_dev_local
  kettle_dev_root = if kettle_dev_dev.match?(/\A(?:true|1|yes|on|enabled)\z/i)
    File.expand_path("../kettle-dev", __dir__)
  elsif kettle_dev_dev.start_with?("/")
    kettle_dev_dev
  else
    File.expand_path(kettle_dev_dev, Dir.home)
  end

  require File.join(kettle_dev_root, "nomono", "lib", "nomono", "bundler")

  eval_nomono_gems(
    gems: %w[
      kettle-changelog
      kettle-deps-floor
      kettle-dev
      kettle-drift
      kettle-family
      kettle-fwd
      kettle-gha-pins
      kettle-ndjson
      kettle-paths
      kettle-rb
      kettle-soup-cover
      kettle-sponsors
      kettle-test
      kettle-wash
      token-resolver
    ],
    prefix: "KETTLE_DEV",
    path_env: "KETTLE_DEV_DEV",
    vendored_gems_env: "VENDORED_GEMS",
    vendor_gem_dir_env: "VENDOR_GEM_DIR",
    debug_env: "KETTLE_DEV_DEBUG"
  )
else
  gem "kettle-family", "~> 1.3", ">= 1.3.66"
end

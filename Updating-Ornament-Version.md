### Update Ornament version and clean Gemfile.lock

`bundle update ornament`

Open up the `Gemfile.lock` file and revert any gem versions that have upgraded other than Ornament.

### Generate Ornament

Delete:
1. app/frontend
1. app/views
1. app/helpers

Run `rails generate ornament` and overwrite all by pressing <kbd>a</kbd>.

### Cleanse problem files

1. Delete `uploads_controller`
1. Check routes that homepage is `as: :styleguide` and we don't need a route for `styleguide#index`, remove routes for uploads, remove development conditional around styleguide routes
1. Make sure the yarn command is present in the `config/intializers/react_on_rails.rb` file, should be something like, `config.build_production_command = "yarn install --no-progress --frozen-lockfile --production && RAILS_ENV=production NODE_ENV=production bin/webpack"`

### Add jQuery UI support

Follow [the instructions on the site](http://ornament.katalyst.com.au/styleguide/jquery_ui).
We had a line for hinting at enabling cookies:

```ruby
# app/controllers/accounts_controllers.rb
  response_for :create_fails do
    flash.now[:error] = "Sorry, to log into the Black Duck Open Hub, you must enable cookies in your browser." if request.cookies["_openhub_session"].blank?
  ...
```

This was introduced in [6eebf59b](https://github.com/blackducksw/ohloh/commit/6eebf59b). We can safely assume that current OpenHub users would have their cookies enabled.

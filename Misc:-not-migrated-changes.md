## status: 422 when rendering errors

We had a line that returned a 422 response code on create failure:
```ruby
# app/controllers/accounts_controllers.rb
  response_for :create_fails do
    ...
    render :action => 'new', :status => 422
```
This was introduced in [6eebf59b](https://github.com/blackducksw/ohloh/commit/6eebf59b). The commit message states that this was to make the behaviour consistent with `make_resourceful`. We can safely assume that 422 was introduced in other places for the same reason. We see no use case for handing the 422 response.

## Enable cookies hint

We had a line for hinting at enabling cookies:

```ruby
# app/controllers/accounts_controllers.rb
  response_for :create_fails do
    flash.now[:error] = "Sorry, to log into the Black Duck Open Hub, you must enable cookies in your browser." if request.cookies["_openhub_session"].blank?
  ...
```

This was introduced in [6eebf59b](https://github.com/blackducksw/ohloh/commit/6eebf59b). We can safely assume that current OpenHub users would have their cookies enabled.

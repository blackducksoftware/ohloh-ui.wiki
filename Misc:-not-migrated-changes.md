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

## Rescuing Net::STMPSyntaxError

We had a line in `AccountObserver` to rescue SMTP errors.

```ruby
begin
  AccountNotifier.deliver_signup_notification(account)
rescue Net::SMTPSyntaxError => e
  if e.to_s.include?('Bad recipient address syntax')
    account.errors.add(:email, "The Black Duck Open Hub could not send registration email to <strong class='red'>#{account.email}</strong>. Invalid Email Address provided.")
    raise ActiveRecord::Rollback
  end
end
```

This was introduced in [ddb580fc1](https://github.com/blackducksw/ohloh/commit/ddb580fc1) to resolve a bug reported in [OTWO-1544](https://jira.blackducksoftware.com/browse/OTWO-1544). We get an application error when user uses an email format like `user...@gmail.com`. The ticket is still open and the current fix in Ohloh does not resolve the problem. So we are opting to not migrate this logic but instead introduce a validation for the offending format.
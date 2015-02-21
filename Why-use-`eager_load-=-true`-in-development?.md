Rails' **autoload** feature was introduced to automatically load new modules without reloading the environment in development. It was also aimed at reducing the development boot time.

All `app/**` directories are in the autoload path by default. When a constant is found to be missing, Rails tries to require a matching file from the autoload list.

The following is my understanding of how rails might dynamically require newly added or previously non required modules/constants. The actual implementation may differ, but the idea should be the same.

```ruby
def self.const_missing(name)
  puts name                #=> 'User::Child'
  path = name.underscore   #=> 'user/child'
  # If the module `Child` is defined in the path `app/**/user/child.rb`, it would be required.
  File.exists?("app/models/#{ path }") && require "app/models/#{ path }" ||
  File.exists?("app/controllers/#{ path }") && require "app/controllers/#{ path }" ||
  ...
end
```

```ruby
def self.const_missing(name)
  puts name                #=> 'Orphan'
  path = name.underscore   #=> 'orphan'
  # Rails will expect the module at `app/**/orphan.rb`.
  # Thus for autoloading to work, one must correctly namespace modules placed in subfolders.
  File.exists?("app/models/#{ path }") && require "app/models/#{ path }" ||
  ...
end
```

With `eager_load = false`, Rails requires none of the `app/**` files but instead autoloads them as needed. Thus if a non namespaced module `Orphan` exists at `app/models/user/orphan`, it cannot be accessed at all.

When `eager_load = true`, the `Orphan` module would be required during boot. If the `Orphan` module is added after loading the environment, it would require reloading the environment to be able to access it.

This [blog post](http://urbanautomaton.com/blog/2013/08/27/rails-autoloading-hell/) has a more detailed explanation for the Rails autoloading magic.

#### Ohloh-UI

We needed the following for `FOSSerBadge`:

* It must work with a capitalized **FOSS**
* It must work without a `Badge` namespace(since it's an STI class).
* It must be placed under `app/models/badge`

With `eager_load = false`, the module had to be namespaced with `Badge` and the file had to be named `fos_ser_badge`.

```ruby
FOSSerBadge.to_s.underscore #=> "fos_ser_badge"
```

Hence we had to opt for `eager_load = true` in development. When we introduce another module like `FOSSerBadge` that does not follow the general Rails conventions, we will have to reload the *rails console* or restart the *rails server*.

With the inclusion of the `spring` gem in Rails 4, `eager_load = false` does not seem to be useful anymore.

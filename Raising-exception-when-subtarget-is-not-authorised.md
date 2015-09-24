`can?` and `cannot?` will just return a boolean value to decider whether access is permitted or not. If it is intended that an exception is raised whenever an operation is inappropriate, we can use its variant: `can!` and `cannot!`

When `can!` justifies that an operation is not permitted, that is: denied, it will raise `Bali::AuthorizationError`. Whereby, `cannot!` will raise `Bali::AuthorizationError` if an operation is allowed.

`can!` and `cannot` are invoked with a similar fashion as you would invoke `can?` and `cannot?`

```ruby
  txn.can!(subtarget.roles, :delete)
  txn.cannot!(subtarget, :delete)
  txn.can!(:general_user, :delete)
  My::Transaction.cannot!(subtarget, :new)
```

## About `Bali::AuthorizationError`

`Bali::AuthorizationError` is more than an exception, it contains specific information regarding:

1. `auth_level`: whether it is can, or cannot testing.
2. `role`: the role under which the authorisation is performed.
3. `subtarget`: the object (if passing an object), or string/symbol representing the role.
4. `operation`: the action.
5. `target`: targeted object/class of the authorization.
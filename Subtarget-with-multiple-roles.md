In Bali, a subtarget can have multiple roles.

For example, he is given rights of "monitoring" and "finance".

```ruby
adam = My::Employee.new
adam.roles = [:monitoring, :finance]
```

To authenticate him, just like usual:

```ruby
txn = My::Transaction.last
txn.can?(adam.roles, :edit)
```

It is a bit ugly to see `adam.roles` as the subtarget, it would be better if the code above can be written as:

```ruby
txn = My::Transaction.last
txn.can?(adam, :edit)
```

Fortunately, Bali allows you to do that. With one condition, you specify it manually how Bali should deduct what are the fields/methods to be called when a `My::Employee` object is passed, by doing this:

```ruby
Bali.map_rules do
  roles_for My::Employee, :admin_roles
end
```
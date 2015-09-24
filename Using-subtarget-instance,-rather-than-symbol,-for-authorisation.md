It is possible to pass in real subtarget instance (of a real `My::Employee` class) rather than (1) a symbol, (2) a string or (3) an array of string/symbol for authorisation.

To enable this, specify what is the field/method that is publicly-accessible on the instance, that can be used to gain all the subtarget's role(s). To let Bali know about that field, use `roles_for` as given in example below:

```ruby
Bali.map_rules do
  roles_for My::Employee, :roles
  roles_for My::AdminUser, :admin_roles
  roles_for My::BankUser, :roles

  # rules definition
  # may follow
end
```

`roles_for` accept two parameters: 

1. The class of the subtarget
2. The publicly-accessible field/method to be invoked on it, in order for Bali to be informed of its roles.

By doing so, we can now perform authorization testing as follow:

```ruby
  txn = My::Transaction.new
  current_employee = My::Employee.find_by_id(1)
  txn.can?(current_employee, :print)
```

Rather than:

```ruby
  txn.can?(current_employee.roles, :print)
```
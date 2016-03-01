# Welcome 

Please enjoy using the world's easiest way to do role-based authorisation, in any of your Ruby files, apps, web apps, mobile apps, test specs, and so and so on!

Expect this wiki to contain resources to get you started.

Cheers,
Bali maintainers

# Assumptions

Throughout this wiki, you will see a lot of `My::Transaction` which is a class with the following definition:

```ruby
class My::Transaction
  attr_accessor :is_settled
  attr_accessor :payment_channel

  alias :is_settled? :is_settled
end
```

And `My::SecuredTransaction`, a subclass of `My::Transaction` with the following definition:

```ruby
class My::SecuredTransaction < My::Transaction
end
```

And `My::Employee` with the following definition:

```ruby
class My::Employee
  # working experience in the company
  attr_accessor :exp_years

  # role/roles of this employee
  attr_accessor :roles
end
```

# Table of Contents

1. [How to define rules?](https://github.com/saveav/bali/wiki/How-to-define-rules%3F)
   - [Rules with condition](https://github.com/saveav/bali/wiki/Defining-rule-with-if-unless-condition)
   - [Defining rules for unloaded dynamic class and subtarget](https://github.com/saveav/bali/wiki/Defining-rules-for-unloaded-dynamic-class-and-subtarget)
   - [Defining rules for definite subtarget](https://github.com/saveav/bali/wiki/Defining-rules-for-definite-subtarget)
   - [Defining rules for any/wildcard subtargets](https://github.com/saveav/bali/wiki/Defining-rules-for-wildcard-any-subtarget)
   - [Inheriting rules from some other class](https://github.com/saveav/bali/wiki/Inheriting-rules)
2. [How to do access authorisation?](https://github.com/saveav/bali/wiki/How-to-authorise-a-user-subtarget%3F)
   - [How to let Bali raises an error when an operation is unexpected?](https://github.com/saveav/bali/wiki/Raising-exception-when-subtarget-is-not-authorised)
   - [Using subtarget instance, rather than symbol, for authorisation](https://github.com/saveav/bali/wiki/Using-subtarget-instance,-rather-than-symbol,-for-authorisation)
3. [How if the user has more than one role?](https://github.com/saveav/bali/wiki/Subtarget-with-multiple-roles)
4. [How to pretty-print all defined rules](https://github.com/saveav/bali/wiki/Print-all-defined-rules)
5. [How to integrate with Rails](https://github.com/saveav/bali/wiki/How-to-integrate-Bali-with-Rails%3F)

# Maintainers

1. Adam Pahlevi Baihaqi
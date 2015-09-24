As we learned from [the ways rules are defined](https://github.com/saveav/bali/wiki/How-to-define-rules%3F), rules can be defined within definite subtarget, or [wildcard subtarget](https://github.com/saveav/bali/wiki/Defining-rules-for-wildcard-any-subtarget).

We will look at more detail on how to define rules for definite subtarget. But first, what is definite subtarget?

A definite subtarget is simply code of blocks where you can define rules, specifically for the subtarget in question.

## Defining using arrays

For simple rule, or one-liner, rules can be defined using array:

```ruby
Bali.map_rules do
  rules_for My::Transaction do
    describe "general user", can: [:update, :edit], cant: [:delete]
  end
end
```

When defining the subtarget, "general user" and :general_user is the same thing, so either one can be used although it may be a better idea to use a symbol instead.

By default, if rule is undefined, it will be `cant` so the above code is redundant. It can be written just fine as:

```ruby
    describe "general user", can: [:update, :edit]
```

## Defining using blocks

Rules can also be defined using blocks, and probably, this is the most common ways which one would employ to define rules:

```ruby
Bali.map_rules do
  rules_for My::Transaction, as: :transaction do
    describe(:supreme_user) { can_all }
    describe :admin_user do
      can_all
      cannot :delete
    end
end
```

There are four access verbs you can use to define a rule:

1. `cant_all`
2. `can_all`
3. `can`
4. `cannot`

[Read more about them here](https://github.com/saveav/bali/wiki/How-to-define-rules%3F).

`can` and `cannot` can take array, for example:

```ruby
    describe "finance user" do
      can :update, :delete, :edit
    end
```

## Defining rule with if/unless condition

Sometimes, a role has condition. For example, a transaction may only be deleted if the transaction is already settled.

Bali for sure make it easy for you to do this. You can append `if` or `unless` proc after the verb, such as:

```ruby
can :cancel,
  if: proc { |record| record.payment_channel == "CREDIT_CARD" && !record.is_settled? }
```

This `if` and `unless` `proc` have three variants that can be used to express your rule in sufficient detail:

1. Zero arity
2. One arity
3. Two arity

Given the code example above, it is using the one-arity style. By default, all rules are 0-arity, that is, there is no `if` and `unless` `proc` defined for it.

Let's revise. Say that (for staff) to cancel a transaction, the transaction must not have been settled yet, you need to define the rule by using one-arity rule clause decider:

```ruby
describe :staff do
  can :cancel, if: { |txn| txn.is_settled? }
  # or, can :cancel, unless: { |txn| txn.is_not_settled? } if is_not_settled? is defined
end
```

Good, but, in addition to that, how to allow transaction cancellation only to staff who has 3 years or so experience in working with the company?

In order to do that, we need to resort to 2-arity decider, as follow:

```ruby
describe :staff do
  can :cancel, if: { |txn, usr| txn.is_settled? && usr.exp_years >= 3 }
end
```
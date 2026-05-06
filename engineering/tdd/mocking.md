# When to Mock

Mock at **system boundaries** only:

- External APIs (payment, email, etc.)
- Databases (sometimes - prefer test DB)
- Time/randomness
- File system (sometimes)

Don't mock:

- Your own classes/modules
- Internal collaborators
- Anything you control

## Designing for Mockability

At system boundaries, design interfaces that are easy to mock:

**1. Use dependency injection**

Pass external dependencies in rather than creating them internally:

```text
easy_to_test:
  process_payment(order, payment_client):
    return payment_client.charge(order.total)

hard_to_test:
  process_payment(order):
    client = PaymentClientFromEnvironment()
    return client.charge(order.total)
```

**2. Prefer SDK-style interfaces over generic fetchers**

Create specific functions for each external operation instead of one generic function with conditional logic:

```text
good:
  api.get_user(id)
  api.get_orders(user_id)
  api.create_order(data)

bad:
  api.fetch(endpoint, options)
```

The SDK approach means:
- Each mock returns one specific shape
- No conditional logic in test setup
- Easier to see which endpoints a test exercises
- Type safety per endpoint

Use `docs/agents/project-profile.md` for language-specific mocking idioms and test runner commands.

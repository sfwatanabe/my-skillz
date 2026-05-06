# Good and Bad Tests

## Good Tests

**Integration-style**: Test through real interfaces, not mocks of internal parts.

```text
test "user can checkout with valid cart":
  cart = create_cart()
  cart.add(product)

  result = checkout(cart, payment_method)

  assert result.status == "confirmed"
```

Characteristics:

- Tests behavior users/callers care about
- Uses public API only
- Survives internal refactors
- Describes WHAT, not HOW
- One logical assertion per test

## Bad Tests

**Implementation-detail tests**: Coupled to internal structure.

```text
test "checkout calls payment processor":
  payment_processor = mock()

  checkout(cart, payment_processor)

  assert payment_processor.process_was_called_with(cart.total)
```

Red flags:

- Mocking internal collaborators
- Testing private methods
- Asserting on call counts/order
- Test breaks when refactoring without behavior change
- Test name describes HOW not WHAT
- Verifying through external means instead of interface

```text
test "create user saves to database":
  create_user(name: "Alice")

  row = database.query("users where name is Alice")

  assert row exists

test "create user makes user retrievable":
  user = create_user(name: "Alice")

  retrieved = get_user(user.id)

  assert retrieved.name == "Alice"
```

For language-specific examples and command shapes, read `docs/agents/project-profile.md` and only the matching language profile.

# Interface Design for Testability

Good interfaces make testing natural:

1. **Accept dependencies, don't create them**

   ```text
   testable: process_order(order, payment_gateway)

   hard_to_test:
     process_order(order):
       gateway = new PaymentGatewayFromEnvironment()
       ...
   ```

2. **Return results, don't produce side effects**

   ```text
   testable: discount = calculate_discount(cart)

   hard_to_test:
     apply_discount(cart):
       cart.total = cart.total - discount
   ```

3. **Small surface area**
   - Fewer methods = fewer tests needed
   - Fewer params = simpler test setup

For ecosystem-specific interface idioms, read `docs/agents/project-profile.md` and only the matching language profile.

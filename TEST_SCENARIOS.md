
# Smart Inventory Assistant - Test Scenarios

## TC-01: View All Products
User: Show me all available products.
Expected: Agent displays all products with their stock quantities.

## TC-02: Check Product Stock
User: How many laptops are available?
Expected: Agent returns the current laptop quantity.

## TC-03: Identify Low Stock
User: Which products need restocking?
Expected: Agent identifies products below their reorder levels.

## TC-04: Restocking Recommendation
User: How many keyboards should I order?
Expected: Agent calculates the quantity needed to reach the reorder level.

## TC-05: Unknown Product
User: Check the stock of a smartphone.
Expected: Agent informs the user if the product is not found.

## TC-06: Invalid Stock Update
User: Add -10 laptops.
Expected: Agent rejects the invalid quantity.

## TC-07: Stock Update Confirmation
User: Add 10 keyboards.
Expected: Agent validates the request and asks for confirmation before updating stock.

## TC-08: General Question
User: What is inventory management?
Expected: Agent provides a relevant explanation.

## Success Criteria
- Accurate inventory information.
- Correct identification of low-stock products.
- Valid restocking recommendations.
- Proper input validation.
- Confirmation before stock updates.

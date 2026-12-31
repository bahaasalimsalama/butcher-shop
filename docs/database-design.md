# Database Design (ERD Plan) - PostgreSQL 19

## Entities
- **Users**: id, email, password_hash, role (admin, customer), created_at
- **Categories**: id, name, description
- **Products**: id, category_id, name, description, base_price, unit_type (piece, weight, carton), created_at
- **Orders**: id, user_id, status (pending, shipped, delivered), total_amount, created_at
- **OrderItems**: id, order_id, product_id, quantity, price_at_purchase

## Relationships
- A category can have many products.
- A user can have many orders.
- An order can have many order items (linked to products).

*Note: This schema will evolve as we refine the 'Store Product' logic (e.g., weight vs. piece handling).*

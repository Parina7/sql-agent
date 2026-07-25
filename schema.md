DATABASE SCHEMA — Olist E-Commerce

Table: customers
- customer_id (varchar, PK) — unique ID per order (note: a real person can have multiple customer_ids across orders)
- customer_unique_id (varchar) — the actual unique customer identifier across orders
- customer_zip_code_prefix (varchar)
- customer_city (varchar)
- customer_state (varchar)

Table: orders
- order_id (varchar, PK)
- customer_id (varchar, FK -> customers.customer_id)
- order_status (varchar) — e.g. delivered, shipped, canceled
- order_purchase_timestamp, order_approved_at, order_delivered_carrier_date, order_delivered_customer_date, order_estimated_delivery_date (timestamps)

Table: order_items
- order_id (varchar, FK -> orders.order_id)
- order_item_id (integer) — line item number within an order
- product_id (varchar, FK -> products.product_id)
- seller_id (varchar, FK -> sellers.seller_id)
- price (numeric)
- freight_value (numeric)

Table: order_payments
- order_id (varchar, FK -> orders.order_id)
- payment_sequential (integer)
- payment_type (varchar) — credit_card, boleto, voucher, debit_card
- payment_installments (integer)
- payment_value (numeric)

Table: order_reviews
- review_id (varchar, PK)
- order_id (varchar, FK -> orders.order_id)
- review_score (integer, 1-5)
- review_comment_title, review_comment_message (text)
- review_creation_date, review_answer_timestamp (timestamps)

Table: products
- product_id (varchar, PK)
- product_category_name (varchar, FK -> product_category_name_translation.product_category_name) — in Portuguese
- product_name_lenght, product_description_lenght, product_photos_qty (integer)
- product_weight_g, product_length_cm, product_height_cm, product_width_cm (integer)

Table: sellers
- seller_id (varchar, PK)
- seller_zip_code_prefix (varchar)
- seller_city, seller_state (varchar)

Table: product_category_name_translation
- product_category_name (varchar, PK) — Portuguese
- product_category_name_english (varchar) — English translation

KEY RELATIONSHIPS:
customers 1---N orders (via customer_id)
orders 1---N order_items (via order_id)
orders 1---N order_payments (via order_id)
orders 1---1 order_reviews (via order_id, usually one review per order)
order_items N---1 products (via product_id)
order_items N---1 sellers (via seller_id)
products N---1 product_category_name_translation (via product_category_name)
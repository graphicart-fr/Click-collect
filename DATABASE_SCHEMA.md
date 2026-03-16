# Database Schema Design

## 1. Users Table
Stores both administrators and customers.
- `id`: Primary Key
- `name`: String
- `email`: String (Unique)
- `phone`: String (Nullable)
- `password`: String
- `role`: Enum ('admin', 'customer') - Default 'customer'
- `address`: Text (Nullable, default address)
- `remember_token`: String
- `created_at`, `updated_at`

## 2. Categories Table
Menu categories (e.g., "Burgers", "Drinks").
- `id`: Primary Key
- `name`: String
- `slug`: String (Unique)
- `description`: Text (Nullable)
- `image`: String (Nullable)
- `sort_order`: Integer (Default 0)
- `is_active`: Boolean (Default true)
- `created_at`, `updated_at`

## 3. Menu Items Table
The actual food items.
- `id`: Primary Key
- `category_id`: Foreign Key -> categories.id
- `name`: String
- `slug`: String (Unique)
- `description`: Text
- `price`: Decimal(8, 2)
- `image`: String
- `is_available`: Boolean (Default true)
- `tags`: JSON (Nullable) - e.g., ["Spicy", "Vegan"]
- `created_at`, `updated_at`

## 4. Menu Item Options Table
Grouping for options (e.g., "Size", "Toppings").
- `id`: Primary Key
- `menu_item_id`: Foreign Key -> menu_items.id
- `name`: String (e.g., "Size", "Extra Toppings")
- `type`: Enum ('radio', 'checkbox') - 'radio' for single choice (Small/Medium/Large), 'checkbox' for multiple (Cheese, Bacon)
- `is_required`: Boolean (Default false)
- `created_at`, `updated_at`

## 5. Option Values Table
The specific choices for an option group.
- `id`: Primary Key
- `menu_item_option_id`: Foreign Key -> menu_item_options.id
- `name`: String (e.g., "Large", "Cheese")
- `price`: Decimal(8, 2) (Additional cost, can be 0.00)
- `created_at`, `updated_at`

## 6. Orders Table
- `id`: Primary Key
- `user_id`: Foreign Key -> users.id (Nullable for guest checkout if allowed, or required)
- `customer_details`: JSON (Stores name, email, phone, address at time of order)
- `total_amount`: Decimal(8, 2)
- `status`: Enum ('pending', 'preparing', 'ready', 'completed', 'cancelled')
- `payment_method`: String (e.g., 'stripe', 'cod', 'paypal')
- `payment_status`: Enum ('pending', 'paid', 'failed', 'refunded')
- `notes`: Text (Nullable)
- `created_at`, `updated_at`

## 7. Order Items Table
- `id`: Primary Key
- `order_id`: Foreign Key -> orders.id
- `menu_item_id`: Foreign Key -> menu_items.id
- `name`: String (Snapshot of item name)
- `quantity`: Integer
- `price`: Decimal(8, 2) (Unit price at time of order)
- `options_snapshot`: JSON (Selected options details: names/prices)
- `subtotal`: Decimal(8, 2)
- `created_at`, `updated_at`

## 8. Reviews Table
- `id`: Primary Key
- `user_id`: Foreign Key -> users.id
- `menu_item_id`: Foreign Key -> menu_items.id (Nullable, if reviewing restaurant generally)
- `rating`: Integer (1-5)
- `comment`: Text
- `is_approved`: Boolean (Default false)
- `created_at`, `updated_at`

## 9. Settings Table
Store site configuration.
- `id`: Primary Key
- `key`: String (Unique)
- `value`: Text (Nullable)
- `created_at`, `updated_at`

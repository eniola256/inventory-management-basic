# Database check - Member 13
Alimi Inioluwa Roqeeb, F/ND/25/3210313

- Database: MySQL 8.0.46, database inventory_management, user inventory_app
- Password: set in the DB_PASSWORD environment variable, not stored in the repository
- Table: stock_items (9 columns)
- Save: ORD-313 (HP LaserJet Toner, 10 items, Pending) added through + New Stock
- Fetch: SELECT * FROM stock_items returned 4 rows, including ORD-313
- Update: UPDATE stock_items SET items = 9 WHERE order_id = 'ORD-313' (1 row changed)
- Login credentials: not stored in the database; SHOW TABLES lists only stock_items

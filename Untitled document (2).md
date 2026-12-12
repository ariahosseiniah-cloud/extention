MASTER TECHNICAL SPECIFICATION 

WooCommerce Inventory Bridge 

Version: 1.0 Project Type: Single-Store WooCommerce Integration Plugin Status: Ready for Development Target Client: Android Application Backend: WordPress / WooCommerce Architecture: Modular Monolith API Architecture: Custom REST API Communication: Direct HTTPS Synchronization: Hybrid (Event-driven + Scheduled Reconciliation) 

--- 

1. PROJECT OVERVIEW 

- 1.1 Objective 

Develop a production-ready WordPress/WooCommerce plugin named WooCommerce Inventory Bridge. 

The plugin acts as the central communication and business-logic layer between a WooCommerce website and an Android inventory-management application. 

The plugin must expose a secure, versioned REST API that allows the Android application to: 

1. Retrieve WooCommerce products and their information. 

2. Retrieve product images and galleries. 

3. Retrieve product prices. 

4. Retrieve product IDs, SKUs and custom product codes. 

5. Retrieve variable product attributes, including sizes and colors. 

6. Retrieve stock quantities for individual variations. 

7. Increase, decrease and set inventory quantities. 

8. Create new variable products. 

9. Create and manage product variations. 

10. Upload product images. 

11. Update product information and prices. 

12. Delete products. 

13. Receive website changes through synchronization. 

14. Maintain consistent inventory data between online and physical sales. 

The plugin must serve as the single central integration layer. 

The Android application must never access the WordPress database directly. 

All business operations must pass through the plugin's REST API. 

# 1.2 Core Architecture Decisions 

Decision| Specification Store architecture| Single Store Communication| Direct API API protocol| REST / HTTPS Data format| JSON Plugin language| PHP Platform| WordPress Commerce engine| WooCommerce Database| MySQL Product identification| Manually assigned SKU / Product Code WooCommerce Product ID| Automatically generated Variation ID| Automatically generated Synchronization| Hybrid Main inventory authority| WooCommerce Offline operations| Android Local Queue Android platform| Kotlin Architecture| Modular Monolith API version| v1 

# 1.3 Project Scope 

Included in Version 1 

- Product retrieval 

- Product creation 

- Product editing 

- Product deletion 

- Variable product support 

- Variation management 

- Size and color attributes 

- Product image upload 

- Product gallery management 

- Inventory management 

- Price management 

- Authentication 

- Device management 

- Activity logging 

- Inventory history 

- Change tracking 

- Webhook-based event detection 

- Scheduled reconciliation 

- Offline synchronization support 

- API documentation 

Excluded from Version 1 

- Multi-store management 

- Customer shopping application 

- Customer CRM 

- AI product recognition 

- Automatic image-based product identification 

- Customer loyalty systems 

- Subscription billing 

- Discount-code management 

- External marketplace integrations 

The plugin must remain extensible so these capabilities can be introduced later without redesigning its core. 

--- 

2. SYSTEM ARCHITECTURE 

- 2.1 High-Level Architecture 

The system consists of three primary layers. 

Layer A: Android Application 

Responsibilities: 

- User interface 

- Product browsing 

- Product creation forms 

- Image selection and upload 

- Inventory management interface 

- Physical sales recording 

- Local database 

- Offline operation queue 

- API communication 

- Synchronization state management 

The Android application must not implement WooCommerce-specific business logic. 

Layer B: WooCommerce Inventory Bridge 

This is the central system. 

Responsibilities: 

- API authentication 

- Authorization 

- Input validation 

- Product operations 

- Variation operations 

- Inventory operations 

- Pricing operations 

- Media operations 

- Synchronization 

- Event tracking 

- Activity logging 

- Conflict handling 

All incoming requests must pass through the plugin's validation and business-logic services. 

Layer C: WordPress and WooCommerce 

Responsibilities: 

- Persistent product storage 

- Product variations 

- Inventory data 

- Product prices 

- Product attributes 

- Media Library 

- Order processing 

- Native WooCommerce stock management 

WooCommerce remains the source of truth for product and inventory information. 

- 2.2 Architectural Pattern 

Use a Modular Monolith. 

Do not use microservices for Version 1. 

Each module must have independent responsibilities and communicate through clearly defined service interfaces. 

The plugin must use: 

- WordPress Plugin API 

- WordPress REST API 

- WooCommerce CRUD API 

- WooCommerce Hooks 

- WordPress Database API 

- WordPress Media API 

- Action Scheduler when available through WooCommerce 

Direct SQL manipulation of WooCommerce product and inventory records is prohibited. 

Direct SQL may be used for the plugin's own custom tables and for explicitly designed atomic operations where necessary. 

# 2.3 Data Ownership 

Data| Source of Truth Product information| WooCommerce Product ID| WooCommerce Product Code / SKU| WooCommerce Variation information| WooCommerce Variation ID| WooCommerce Product images| WordPress Media Library Product prices| WooCommerce Inventory| WooCommerce Sync events| Plugin database Device information| Plugin database Activity logs| Plugin database Offline pending sales| Android local database 

The plugin must never maintain an independent authoritative copy of WooCommerce inventory. 

--- 

# 3. PLUGIN FOLDER STRUCTURE 

Use the following production-oriented structure. 

woocommerce-inventory-bridge/ 

├── woocommerce-inventory-bridge.php │ ├── uninstall.php │ ├── composer.json │ ├── readme.txt │ ├── includes/ │ │   ├── Core/ │   │   ├── Plugin.php │   │   ├── Loader.php │   │   ├── Installer.php │   │   ├── Uninstaller.php │   │   └── DependencyChecker.php │   │ │   ├── API/ │   │   ├── Routes.php │   │   ├── Response.php │   │   ├── RequestValidator.php │   │   ├── ErrorHandler.php │   │   └── Pagination.php │   │ │   ├── Auth/ │   │   ├── Authentication.php │   │   ├── TokenManager.php │   │   ├── DeviceManager.php 

- │   │   └── Permissions.php 

- │   │ │   ├── Products/ 

- │   │   ├── ProductController.php 

- │   │   ├── ProductService.php 

- │   │   ├── ProductRepository.php 

- │   │   ├── VariationService.php 

- │   │   └── AttributeService.php │   │ │   ├── Inventory/ 

- │   │   ├── InventoryController.php │   │   ├── StockService.php 

- │   │   ├── StockValidator.php 

- │   │   ├── StockLockManager.php 

- │   │   └── StockHistory.php 

- │   │ │   ├── Pricing/ │   │   ├── PricingController.php │   │   └── PricingService.php │   │ │   ├── Media/ │   │   ├── MediaController.php │   │   └── MediaService.php │   │ │   ├── Sync/ │   │   ├── SyncController.php │   │   ├── SyncManager.php │   │   ├── EventListener.php │   │   ├── ChangeLog.php │   │   ├── CursorManager.php │   │   └── Reconciliation.php │   │ │   ├── Logs/ │   │   ├── ActivityLogger.php │   │   └── AuditService.php │   │ │   ├── Admin/ │   │   ├── AdminMenu.php │   │   ├── Dashboard.php │   │   ├── Settings.php │   │   └── DeviceManagement.php │   │ │   └── Database/ │       ├── Schema.php │       ├── Migration.php │       └── DatabaseManager.php │ ├── admin/ │   ├── css/ │   └── js/ │ ├── languages/ │ ├── assets/ │ └── tests/ ├── Unit/ ├── Integration/ └── API/ 

Use PSR-4 autoloading through Composer. 

Use a unique PHP namespace: 

"InventoryBridge\" 

All plugin classes must avoid global namespace pollution. 

--- 

4. DATABASE ARCHITECTURE 

- 4.1 General Rules 

WooCommerce products and variations must remain in WooCommerce's native storage. 

Do not duplicate product tables. 

The plugin must create its own tables for: 

- Devices 

- Authentication tokens 

- Inventory history 

- Activity logs 

- Synchronization events 

- Idempotency records 

- Synchronization cursors 

- Inventory operation coordination 

All tables must use the WordPress database prefix. 

All tables must use InnoDB. 

Use "dbDelta()" for initial table creation and versioned migrations for future changes. 

All timestamps must be stored in UTC. 

# 4.2 Table: wp_ib_devices 

Purpose: Register authorized Android devices. 

Fields: 

Field| Type id| BIGINT UNSIGNED device_uuid| VARCHAR(100) device_name| VARCHAR(190) platform| VARCHAR(30) app_version| VARCHAR(50) user_id| BIGINT UNSIGNED status| VARCHAR(20) last_seen_at| DATETIME NULL created_at| DATETIME updated_at| DATETIME 

Requirements: 

- Unique device UUID. 

- Device revocation. 

- Device status management. 

- Device ownership. 

- Last activity tracking. 

- 4.3 Table: wp_ib_tokens 

Purpose: Store authentication token metadata. 

Fields: 

Field| Type id| BIGINT UNSIGNED device_id| BIGINT UNSIGNED token_hash| CHAR(64) token_type| VARCHAR(20) expires_at| DATETIME revoked_at| DATETIME NULL created_at| DATETIME 

Never store raw access tokens. 

Store a cryptographic hash of each token. 

Access tokens must be revocable independently. 

- 4.4 Table: wp_ib_stock_history 

Purpose: Maintain a complete inventory history. 

Fields: 

Field| Type id| BIGINT UNSIGNED event_uuid| VARCHAR(100) product_id| BIGINT UNSIGNED variation_id| BIGINT UNSIGNED NULL old_quantity| DECIMAL(19,4) NULL new_quantity| DECIMAL(19,4) quantity_delta| DECIMAL(19,4) operation| VARCHAR(20) source| VARCHAR(30) user_id| BIGINT UNSIGNED NULL device_id| BIGINT UNSIGNED NULL reference_id| VARCHAR(100) NULL created_at| DATETIME 

Supported sources: 

- android - pos - website - online_order 

- admin 

- system 

Requirements: 

- Never overwrite historical records. 

- Record the previous and new quantity. 

- Record the operation source. 

- Support product-level and variation-level inventory. 

- 4.5 Table: wp_ib_change_log 

Purpose: Maintain the event stream for synchronization. 

Fields: 

Field| Type id| BIGINT UNSIGNED event_uuid| VARCHAR(100) entity_type| VARCHAR(30) 

entity_id| BIGINT UNSIGNED event_type| VARCHAR(80) payload| LONGTEXT created_at| DATETIME 

Requirements: 

- Auto-incrementing event cursor. 

- Unique event UUID. 

- JSON-compatible payload. 

- Immutable event records. 

- Indexed cursor and creation time. 

Examples of event types: 

product.created product.updated product.deleted 

variation.created variation.updated variation.deleted 

stock.updated price.updated media.updated 

The event stream must not contain sensitive authentication data. 

- 4.6 Table: wp_ib_sync_state 

Purpose: Maintain per-device synchronization state. 

Fields: 

Field| Type id| BIGINT UNSIGNED device_id| BIGINT UNSIGNED acknowledged_cursor| BIGINT UNSIGNED bootstrap_status| VARCHAR(20) bootstrap_token| VARCHAR(100) NULL last_sync_at| DATETIME NULL updated_at| DATETIME 

Each device must maintain its own acknowledged cursor. 

One device must never advance another device's cursor. 

# 4.7 Table: wp_ib_idempotency 

Purpose: Prevent duplicate operations. 

Fields: 

Field| Type id| BIGINT UNSIGNED device_id| BIGINT UNSIGNED request_id| VARCHAR(100) request_hash| CHAR(64) response_payload| LONGTEXT NULL status| VARCHAR(20) created_at| DATETIME expires_at| DATETIME 

Unique index: 

"(device_id, request_id)" 

Requirements: 

- Repeated requests must not repeat stock operations. 

- Same request ID with different payload must be rejected. 

- Store the original result. 

- Support request recovery after network interruptions. 

- Expired records may be cleaned up after an appropriate retention period. 

- 4.8 Table: wp_ib_inventory_locks 

Purpose: Coordinate inventory operations where a shared database locking mechanism is required. 

Fields: 

Field| Type id| BIGINT UNSIGNED stock_key| VARCHAR(100) lock_owner| VARCHAR(100) expires_at| DATETIME 

created_at| DATETIME 

Use unique stock keys to coordinate operations for individual products and variations. 

The implementation must define safe lock acquisition, expiration and release behavior. 

The locking mechanism must be compatible with the WooCommerce checkout and stockmanagement lifecycle. 

--- 

5. PRODUCT DATA MODEL 

- 5.1 Product Identification 

Every product must support: 

- WooCommerce Product ID 

- Product SKU / Product Code 

- Product Name 

- Product Type 

- Product Description 

- Product Status 

- Regular Price 

- Sale Price 

- Main Image 

- Product Gallery 

- Product Attributes 

- Variations 

The manually entered product code must be stored using WooCommerce's native SKU mechanism unless a separately justified custom identifier is required. 

SKU must be unique. 

WooCommerce must generate internal product IDs. 

- 5.2 Variable Products 

Variable products are mandatory. 

The plugin must support: 

- Variable parent products 

- Global attributes 

- Product-specific attributes 

- Attribute terms 

- Multiple variations 

- Independent variation SKUs 

- Independent variation stock 

- Independent variation pricing 

- Variation images 

Example: 

Product: { "name": "Nike Air Max", "sku": "NK-AM-001", "type": "variable", "regular_price": "2500000", "attributes": [ { "name": "Size", "options": ["38", "39", "40", "41"], "variation": true }, { "name": "Color", "options": ["Black", "White"], "variation": true } ] } Variation: { "sku": "NK-AM-001-BLK-38", "attributes": [ { "name": "Size", "option": "38" }, { "name": "Color", "option": "Black" 

} ], "regular_price": "2500000", "manage_stock": true, "stock_quantity": 2 } 

The plugin must ensure that: 

- Every variation belongs to the correct parent. 

- Attribute combinations are valid. 

- Duplicate combinations are rejected. 

- Variation SKUs are unique. 

- Stock is managed at the correct level. 

For variable products, parent inventory must not be independently manipulated when inventory is managed at the variation level. 

--- 

6. REST API SPECIFICATION 

- 6.1 API Namespace 

Base URL: 

https://example.com/wp-json/inventory/v1/ 

All endpoints must use this namespace. 

All endpoints must have explicit permission callbacks. 

Use consistent HTTP status codes and response formats. 

# 6.2 Standard Success Response 

{ "success": true, "data": {}, "meta": { "request_id": "req-10001", "timestamp": "2026-12-11T18:00:00Z" } } 

# 6.3 Standard Error Response 

{ "success": false, "error": { "code": "insufficient_stock", "message": "Insufficient inventory.", "details": {} }, "meta": { "request_id": "req-10002" } } 

Never expose PHP stack traces, database credentials, tokens or internal file paths through API responses. 

6.4 Authentication Endpoints 

Method| Endpoint| Purpose POST| /auth/login| Authenticate POST| /auth/refresh| Refresh access token POST| /auth/logout| Revoke session GET| /auth/me| Current user and permissions 

6.5 Product Endpoints 

Method| Endpoint| Purpose GET| /products| List products GET| /products/{id}| Product details GET| /products/search| Search products POST| /products| Create product PUT| /products/{id}| Update product DELETE| /products/{id}| Delete product GET| /products/{id}/images| Retrieve product images 

Query parameters: 

?page=1 &per_page=50 &search=NK-AM-001 &sku=NK-AM-001 &type=variable 

&status=publish &modified_after=2026-12-10T00:00:00Z 

Maximum "per_page" must be configurable and capped. 

# 6.6 Variation Endpoints 

Method| Endpoint| Purpose GET| /products/{id}/variations| List variations POST| /products/{id}/variations| Create variation GET| /variations/{id}| Variation details PUT| /variations/{id}| Update variation DELETE| /variations/{id}| Delete variation 

# 6.7 Inventory Endpoints 

Method| Endpoint| Purpose GET| /inventory| Inventory list GET| /inventory/{id}| Inventory details POST| /inventory/adjust| Adjust inventory GET| /inventory/history| Inventory history 

Inventory adjustment request: 

{ "product_id": 1250, "variation_id": 1251, "operation": "decrease", "quantity": 1, "source": "pos", "request_id": "sale-unique-001", "expected_stock": 2 } 

Supported operations: 

- increase - decrease - set 

The "expected_stock" field is an optional optimistic-concurrency condition. 

If the actual stock does not match the expected value, return a conflict response rather than silently applying a stale operation. 

# 6.8 Pricing Endpoints 

Method| Endpoint| Purpose GET| /products/{id}/price| Product price PUT| /products/{id}/price| Update product price PUT| /variations/{id}/price| Update variation price POST| /pricing/bulk-update| Bulk price updates 

Support: 

- Regular price 

- Sale price 

- Sale dates 

- Variation prices 

- Bulk price operations 

All monetary values must use decimal-safe representations. 

# 6.9 Media Endpoints 

Method| Endpoint| Purpose POST| /media/upload| Upload image POST| /products/{id}/images| Attach images PUT| /products/{id}/images| Reorder gallery DELETE| /media/{id}| Delete authorized media 

Image upload must use authenticated multipart requests. 

The plugin must: 

- Validate file MIME types. 

- Enforce size limits. 

- Generate safe filenames. 

- Prevent executable uploads. 

- Use WordPress Media APIs. 

- Attach uploaded images to the correct product. 

- Support featured images and galleries. 

- 6.10 Synchronization Endpoints 

Method| Endpoint| Purpose GET| /sync/bootstrap| Initial synchronization GET| /sync/changes| Retrieve changes 

POST| /sync/ack| Acknowledge changes GET| /sync/status| Synchronization status POST| /sync/reconcile| Request reconciliation 

# 6.11 Device Endpoints 

Method| Endpoint| Purpose GET| /devices| Authorized device list GET| /devices/{id}| Device details POST| /devices/register| Register device DELETE| /devices/{id}| Revoke device 

Device management must require appropriate permissions. 

--- 

7. PRODUCT CREATION WORKFLOW 

Creating a variable product must be handled through a controlled workflow. 

The Android application must be able to submit: 

- Product name 

- Product code 

- Description 

- Category 

- Price 

- Colors 

- Sizes 

- Initial inventory quantities 

- Product images 

- Gallery images 

Recommended workflow: 

1. Validate product information. 

2. Validate SKU uniqueness. 

3. Create parent variable product. 

4. Create or resolve product attributes. 

5. Validate attribute terms. 

6. Save variable attributes on the parent product. 

7. Create each variation. 

8. Set variation attributes. 

9. Set variation SKU. 

10. Set variation prices. 

11. Set variation stock management. 

12. Set variation stock quantities. 

13. Upload images. 

14. Assign featured image and gallery. 

15. Verify the resulting product. 

16. Return generated WooCommerce IDs. 

The process must be recoverable. 

If variation creation fails after the parent product has been created, the API must report partial completion and preserve a recoverable operation state. 

Do not silently create incomplete products. 

Use an operation ID and an idempotency key for product creation. 

--- 

8. INVENTORY MANAGEMENT ENGINE 

- 8.1 Inventory Rules 

WooCommerce is the inventory authority. 

The plugin must support: 

- Increase stock 

- Decrease stock 

- Set stock 

- Read stock 

- Stock history 

- Stock validation 

- Concurrent operation handling 

- 8.2 WooCommerce Integration 

Use WooCommerce product CRUD methods and supported stock-management functions. 

Do not directly edit product stock metadata. 

Use WooCommerce's native stock-management behavior wherever possible. 

The implementation must support the installed WooCommerce version and its product data storage mechanism. 

# 8.3 Concurrency Control 

Inventory operations must be safe under concurrent requests. 

Required protections: 

- Per-stock-item operation coordination. 

- Duplicate request prevention. 

- Fresh stock reads. 

- Expected-value validation where applicable. 

- No negative inventory for managed-stock products unless explicitly configured. 

- Consistent stock status updates. 

- Correct WooCommerce cache invalidation. 

The implementation must investigate and integrate with WooCommerce's native checkout and stock-reservation lifecycle. 

A plugin-only lock is insufficient if the online checkout does not participate in the same coordination mechanism. 

If strict cross-channel concurrency cannot be guaranteed with the supported WooCommerce lifecycle, document that limitation and implement an explicit reservation or safety-stock policy. 

- 8.4 Inventory History 

Every successful adjustment must record: 

- Product ID 

- Variation ID 

- Previous stock 

- New stock 

- Quantity delta 

- Operation 

- Source 

- User 

- Device 

- Timestamp 

- Reference ID 

Failed operations must also be logged in the activity log. 

--- 

9. AUTHENTICATION AND SECURITY 

Security is a mandatory part of the architecture. 

- 9.1 Authentication 

Use dedicated device-bound access tokens. 

Do not expose WooCommerce administrator credentials to Android. 

Authentication must support: 

- Device registration 

- User authentication - Access token issuance 

- Token refresh 

- Token revocation 

- Device revocation 

- Permission checks 

Use secure random token generation. 

Store token hashes, not plaintext tokens. 

Use short-lived access tokens and controlled refresh tokens. 

- 9.2 Authorization 

Define capability-based permissions. 

Suggested permissions: 

ib_read_products ib_create_products ib_edit_products ib_delete_products 

ib_read_inventory ib_adjust_inventory 

ib_read_prices ib_edit_prices 

ib_upload_media ib_manage_devices ib_view_logs ib_manage_settings 

Suggested roles: 

Administrator 

All plugin capabilities. 

Manager 

Product management, pricing and inventory operations. 

Staff 

Read products, read inventory and record authorized physical sales. 

# 9.3 Security Requirements 

Mandatory: 

- HTTPS only. 

- Authentication on every protected endpoint. 

- Permission checks on every write operation. 

- Input sanitization. 

- Output escaping. 

- Nonce protection for relevant WordPress admin actions. - Rate limiting. 

- Token expiration. 

- Token revocation. 

- Device-level access control. 

- SQL injection protection. 

- XSS protection. 

- CSRF protection for browser-based admin operations. 

- Secure file upload validation. 

- Request size limits. 

- Audit logging. 

Use WordPress's native security functions. 

Never trust client-provided user IDs, prices, stock values or product ownership. 

--- 

10. SYNCHRONIZATION ENGINE 

# 10.1 Architecture 

Implement a hybrid synchronization mechanism. 

It consists of: 

1. WooCommerce event listeners. 

2. Persistent change log. 

3. Cursor-based API synchronization. 

4. Scheduled reconciliation. 

5. Device-specific synchronization state. 

# 10.2 Event Detection 

Listen to relevant WooCommerce and WordPress lifecycle events. 

Examples include: 

woocommerce_new_product woocommerce_update_product woocommerce_new_product_variation woocommerce_update_product_variation 

woocommerce_product_set_stock woocommerce_variation_set_stock 

woocommerce_delete_product 

These are examples, not an exhaustive event contract. 

The implementation must verify the appropriate hooks and their payloads against the supported WooCommerce version. 

Avoid recording the same logical change multiple times when several hooks fire for one operation. 

Use event deduplication and controlled event generation. 

10.3 Change Log 

Every relevant change must generate a persistent event. 

Example: 

{ "event_uuid": "evt_10001", "event_type": "stock.updated", "entity_type": "variation", "entity_id": 1251, "payload": { "product_id": 1250, "variation_id": 1251, "old_stock": 2, "new_stock": 1 } } Change events must be immutable. 10.4 Cursor-Based Synchronization The Android application maintains a local cursor. 

Example request: GET /wp-json/inventory/v1/sync/changes?cursor=1000&limit=100 

Example response: 

{ "success": true, "data": { "changes": [], "next_cursor": 1100, "has_more": true } } 

The Android application must: 

1. Fetch changes. 2. Apply them to its local database. 

3. Commit local changes. 

4. Acknowledge the highest contiguous successfully applied cursor. 

The server must never consider an event acknowledged merely because it was returned by the API. 

# 10.5 Bootstrap Synchronization 

Initial synchronization must support: 

- Product pagination. 

- Variation pagination. 

- Image references. 

- Stock data. 

- Price data. 

- Stable snapshot or equivalent consistency controls. 

- Bootstrap completion tracking. 

Changes occurring during bootstrap must not be lost. 

Use a high-water mark or equivalent snapshot strategy, then replay events created after the snapshot. 

# 10.6 Scheduled Reconciliation 

Use Action Scheduler where available. 

Use WordPress Cron only as a fallback. 

Suggested schedule: 

- Incremental sync: on demand. 

- Reconciliation: every 60 minutes. 

- Cleanup: daily. 

- Expired idempotency record cleanup: daily. 

Reconciliation must detect differences between the Android's last known state and current WooCommerce state. 

It must not overwrite WooCommerce inventory with stale Android data. 

- 10.7 Event Retention 

Implement configurable event retention. 

Do not delete unacknowledged events. 

For multiple registered devices, retain events until every active device has acknowledged them or until an explicit administrative reset policy applies. 

Revoked devices must not block retention indefinitely. 

--- 

11. ANDROID OFFLINE COMPATIBILITY CONTRACT 

Although Android is not developed by this plugin, the plugin must support reliable offline recovery. 

Android must maintain a local operation queue. 

Each operation must include: 

- Unique request ID 

- Operation type 

- Product ID 

- Variation ID 

- Requested quantity 

- Creation timestamp 

- Source 

- Sync status 

When connectivity returns: 

1. Android submits pending operations. 

2. The API validates the operation. 

3. Idempotency is checked. 

4. WooCommerce stock is checked. 

5. The operation is executed or rejected. 

6. The result is returned. 

7. Android updates the local operation status. 

Possible results: 

success conflict insufficient_stock invalid_product invalid_variation 

duplicate_request permission_denied 

Offline sales must never be treated as confirmed WooCommerce stock changes until the server accepts them. 

--- 

12. ACTIVITY LOGGING AND AUDITING 

The plugin must record important operations. 

Examples: 

- User login. 

- Device registration. 

- Product creation. 

- Product editing. 

- Product deletion. 

- Variation creation. 

- Inventory increase. 

- Inventory decrease. 

- Price update. 

- Image upload. 

- Sync execution. 

- Authentication failure. 

Every log should include: 

- Actor 

- Device 

- Action 

- Entity 

- Timestamp 

- Result 

- Request ID 

- Relevant before/after values where appropriate 

Never log authentication secrets. 

Provide an admin interface to view and filter logs. 

--- 

# 13. ADMINISTRATOR INTERFACE 

Create a dedicated WordPress admin menu: 

WooCommerce → Inventory Bridge 

Required sections: 

# Dashboard 

- API status 

- Connected devices 

- Last synchronization 

- Recent operations 

- Failed requests 

- Pending events 

# Devices 

- Registered devices 

- Device status 

- Last activity 

- Revoke device 

- View device permissions 

# API Settings 

- API status 

- Token configuration 

- Rate limits 

- API version 

- Synchronization settings 

# Sync Management 

- Last reconciliation 

- Change log status 

- Trigger reconciliation 

- Sync errors 

- Event retention settings 

# Activity Logs 

- User 

- Device 

- Operation 

- Product 

- Date 

- Status 

System Status 

- PHP version 

- WordPress version 

- WooCommerce version 

- Database version 

- Required dependencies 

- Action Scheduler availability 

- REST API availability 

The plugin must not require administrators to edit PHP files manually to configure ordinary settings. 

--- 

14. ERROR HANDLING 

Use standardized error codes. 

Examples: 

Error Code| Meaning authentication_required| Missing authentication invalid_token| Invalid token token_expired| Expired token permission_denied| Insufficient permissions product_not_found| Product does not exist variation_not_found| Variation does not exist duplicate_sku| SKU already exists insufficient_stock| Not enough inventory stock_conflict| Inventory changed concurrently invalid_attributes| Invalid variation attributes invalid_image| Unsupported image sync_cursor_expired| Cursor requires resynchronization duplicate_request| Duplicate operation rate_limit_exceeded| Too many requests 

Use appropriate HTTP status codes: 

- 200: Successful read/update. 

- 201: Resource created. 

- 204: Successful deletion without response body. 

- 400: Invalid request. 

- 401: Authentication required. 

- 403: Permission denied. 

- 404: Resource not found. 

- 409: Conflict. 

- 413: Request too large. 

- 422: Validation failure. 

- 429: Rate limit exceeded. 

- 500: Internal server error. 

- 503: Temporary service unavailability. 

Error messages must be understandable by Android developers and safe for production. 

--- 

15. PERFORMANCE AND SCALABILITY 

Version 1 must be optimized for a store with approximately 100–200 products, while remaining capable of handling several thousand products. 

Requirements: 

- Pagination for all collection endpoints. 

- Indexed plugin tables. 

- Efficient product retrieval. 

- Avoid N+1 queries. 

- Avoid unnecessary full synchronization. 

- Batch image and variation retrieval where appropriate. 

- Use WordPress object caching when available. 

- Use background jobs for large operations. 

- Avoid loading all products into memory. 

- Use bounded batch sizes. 

- Monitor slow database operations. 

The plugin must not require Redis or an external server to function. 

Optional object caching may be supported. 

--- 

# 16. COMPATIBILITY REQUIREMENTS 

The plugin must: 

- Support the supported stable WordPress release. 

- Support the supported stable WooCommerce release. 

- Support WooCommerce HPOS. 

- Use WooCommerce CRUD APIs. 

- Avoid direct dependence on legacy post metadata storage. 

- Support WordPress multisite only if explicitly tested; it is not required for Version 1. 

- Avoid conflicts with common WooCommerce extensions. 

- Use unique function names and namespaces. 

- Include activation dependency checks. 

Define a minimum supported WordPress, WooCommerce and PHP version before release. 

Do not claim compatibility with untested versions. 

--- 

17. TESTING STRATEGY 

Testing must be implemented throughout development. 

- 17.1 Unit Tests 

Test: 

- Request validation. 

- SKU validation. 

- Permission checks. 

- Token validation. 

- Inventory calculation. 

- Idempotency. 

- Event generation. 

- Cursor calculations. 

- Error mapping. 

- 17.2 Integration Tests 

# Test: 

- Product creation. 

- Variable product creation. 

- Variation creation. 

- Variation stock updates. 

- Product deletion. 

- Image upload. 

- Gallery management. 

- Price updates. 

- WooCommerce order stock reduction. 

- Product updates through the WordPress admin. 

17.3 API Tests 

Test all endpoints for: 

- Correct responses. 

- Invalid input. 

- Unauthorized requests. 

- Insufficient permissions. 

- Missing products. 

- Duplicate SKUs. 

- Invalid variations. 

- Large requests. 

- Rate limiting. 

- 17.4 Concurrency Tests 

Mandatory scenarios: 

Scenario A: 

Initial stock = 2. 

Two Android requests each attempt to decrease stock by 1. 

Expected result: both operations may succeed sequentially, resulting in stock = 0. 

Scenario B: 

Initial stock = 1. 

Two requests attempt to decrease stock by 1 simultaneously. 

Expected result: exactly one operation succeeds and the other receives an insufficient-stock or conflict response. 

Scenario C: 

An online order and an Android sale attempt to consume the final unit simultaneously. 

Expected result: the shared stock coordination strategy must prevent both from successfully consuming the same unit. 

If the installed WooCommerce lifecycle cannot provide this guarantee, the test must fail and the deployment must use a documented reservation or safety-stock policy. 

# 17.5 Synchronization Tests 

Test: 

- Initial synchronization. 

- Incremental synchronization. 

- Duplicate event handling. 

- Missing event recovery. 

- Cursor acknowledgment. 

- Device reconnection. 

- Product deletion synchronization. 

- Large event batches. 

- Bootstrap during ongoing website activity. 

# 17.6 Offline Tests 

Test: 

- Internet disconnection. 

- Queued physical sales. 

- Reconnection. 

- Duplicate request recovery. 

- Insufficient stock during replay. 

- Conflict reporting. 

- Multiple devices reconnecting. 

--- 

18. DEVELOPMENT ROADMAP 

Development must follow these phases. 

Phase 1 — Foundation 

Deliverables: 

- Plugin bootstrap. 

- Dependency checker. 

- Composer autoloading. 

- Modular architecture. 

- Database installer. 

- Database migrations. 

- API namespace. 

- Standard responses. 

- Error handling. 

- Authentication foundation. 

- Permission system. 

# Acceptance criteria: 

The plugin installs successfully, activates without errors and exposes a secure test endpoint. 

# Phase 2 — Product Engine 

Deliverables: 

- Product listing. 

- Product details. 

- Product search. 

- SKU search. 

- Product images. 

- Product galleries. 

- Product attributes. 

- Variation retrieval. 

- Price retrieval. 

Acceptance criteria: 

The Android client can retrieve all relevant product information without using the WooCommerce standard API directly. 

Phase 3 — Inventory Engine 

Deliverables: 

- Stock retrieval. 

- Stock increase. 

- Stock decrease. 

- Stock setting. 

- Inventory history. 

- Idempotency. 

- Concurrency coordination. 

- WooCommerce checkout integration. 

Acceptance criteria: 

Inventory changes through Android correctly update WooCommerce and remain consistent with website orders. 

Phase 4 — Product Creation Engine 

Deliverables: 

- Parent product creation. 

- Variable product creation. 

- Attribute management. 

- Variation creation. 

- Variation pricing. 

- Variation stock. 

- Image upload. 

- Gallery management. 

- Product editing. 

- Product deletion. 

Acceptance criteria: 

A complete variable product can be created through the Android application. 

Phase 5 — Synchronization Engine 

Deliverables: 

- WooCommerce event listeners. 

- Persistent change log. 

- Cursor synchronization. 

- Bootstrap. 

- Device-specific synchronization state. 

- Acknowledgment. 

- Scheduled reconciliation. 

- Error recovery. 

Acceptance criteria: 

Changes made through WooCommerce and Android are reflected consistently in both systems. 

Phase 6 — Production Readiness 

Deliverables: 

- Security testing. 

- Performance testing. 

- Compatibility testing. 

- HPOS testing. 

- Concurrency testing. 

- Offline testing. 

- Admin dashboard. 

- API documentation. 

- Installation guide. 

- Release package. 

Acceptance criteria: 

All mandatory test scenarios pass and the plugin is ready for controlled production deployment. 

--- 

19. API DOCUMENTATION REQUIREMENTS 

The developer must produce OpenAPI 3.1 documentation. 

The documentation must include: 

- All API endpoints. 

- HTTP methods. 

- Authentication requirements. 

- Permission requirements. 

- Request schemas. 

- Response schemas. 

- Error codes. 

- Pagination. 

- Idempotency behavior. 

- Synchronization behavior. 

- Image upload format. 

- Example requests. 

- Example responses. 

Generate an OpenAPI JSON or YAML file. 

Android developers must be able to implement the integration without inspecting the plugin's PHP source code. 

--- 

# 20. DEPLOYMENT REQUIREMENTS 

The final deliverable must include: 

1. Installable WordPress plugin ZIP. 

2. Complete PHP source code. 

3. Database migration files. 

4. OpenAPI documentation. 

5. Installation instructions. 

6. Configuration instructions. 

7. Authentication documentation. 

8. Testing report. 

9. Compatibility report. 

10. Version and changelog information. 

The plugin must support clean installation and upgrade from previous plugin versions. 

Deactivation must not delete user data. 

Uninstallation must follow an explicit data-retention policy and require deliberate confirmation before deleting operational data. 

--- 

21. DEVELOPMENT RULES FOR AI CODING AGENTS 

The AI coding agent must follow these rules throughout development. 

1. Read and understand this entire specification before writing code. 

2. Do not generate the entire plugin in one uncontrolled operation. 

3. Develop one phase at a time. 

4. Do not skip required modules. 

5. Do not replace WooCommerce functionality with custom implementations unnecessarily. 

6. Never directly modify WooCommerce database records for ordinary product and stock operations. 

7. Use WooCommerce CRUD APIs. 

8. Maintain separation between controllers, services and repositories. 

9. Implement authentication and permissions before exposing write operations. 

10. Use database migrations for schema changes. 

11. Add tests alongside implementation. 

12. Validate all incoming API requests. 

13. Never expose secrets. 

14. Never silently ignore failed operations. 

15. Never overwrite WooCommerce inventory with stale Android data. 

16. Preserve backward compatibility within API v1. 

17. Document all architectural deviations. 

18. Do not mark a phase complete until its acceptance criteria pass. 

19. Run PHP linting and automated tests after each implementation phase. 

20. Provide a development report after every phase. 

If an implementation decision is ambiguous, document the alternatives and select the safest WooCommerce-compatible solution. 

Do not invent unsupported WooCommerce hooks or methods. 

Verify all WooCommerce API methods and lifecycle hooks against the actual supported version. 

--- 

22. FINAL ACCEPTANCE CRITERIA 

The plugin is considered Version 1 complete only when all of the following are true: 

- [ ] Plugin installs and activates successfully. 

- [ ] Android can authenticate securely. 

- [ ] Android can retrieve products. 

- [ ] Android can retrieve product IDs and SKUs. 

- [ ] Android can retrieve product images. 

- [ ] Android can retrieve prices. 

- [ ] Android can retrieve sizes and colors. 

- [ ] Android can retrieve each variation's inventory. 

- [ ] Android can increase inventory. 

- [ ] Android can decrease inventory. 

- [ ] Android can set inventory. 

- [ ] Duplicate requests cannot cause duplicate stock operations. 

- [ ] Concurrent inventory operations are safely handled. 

- [ ] Android can create variable products. 

- [ ] Android can create variations. 

- [ ] Android can upload product images. 

- [ ] Android can edit products. 

- [ ] Android can delete products. 

- [ ] Website changes are detected. 

- [ ] Android can retrieve incremental changes. 

- [ ] Synchronization survives temporary disconnection. 

- [ ] Offline sales are queued and safely reconciled. 

- [ ] Activity logs are available. 

- [ ] Authentication tokens can be revoked. 

- [ ] HPOS compatibility is verified. 

- [ ] OpenAPI documentation is complete. 

- [ ] All mandatory automated tests pass. 

--- 

# 23. FINAL ARCHITECTURAL PRINCIPLE 

WooCommerce Inventory Bridge must operate as a dedicated integration and business-logic layer between the Android application and WooCommerce. 

The architecture must follow these principles: 

1. WooCommerce owns the data. 

Products, variations, prices and inventory remain authoritative in WooCommerce. 

2. The plugin owns the integration logic. 

All validation, authentication, synchronization and business operations belong to the plugin. 

3. Android owns the user experience. 

The application provides product management, inventory controls, physical sales recording and offline workflows. 

4. Every operation must be traceable. 

Inventory changes, product changes and synchronization events must be auditable. 

5. Synchronization must be recoverable. 

Temporary network failures must never silently discard accepted operations or permanently lose website changes. 

6. The architecture must remain modular. 

Future capabilities must be addable without rebuilding the central system. 

7. Production safety takes priority over implementation speed. 

Security, data integrity, inventory correctness and WooCommerce compatibility are mandatory. 

--- 

END OF MASTER TECHNICAL SPECIFICATION 

Project: WooCommerce Inventory Bridge Specification Version: 1.0 Architecture Status: Defined Development Status: Ready to Begin Phase 1 

Primary Development Instruction: 

Build a secure, modular, production-ready WooCommerce plugin according to this specification. Treat this document as the architectural source of truth. Implement the plugin incrementally, verify every phase through automated tests, and never compromise WooCommerce data integrity or inventory consistency. 

# MASTER PROMPT 

WooCommerce Inventory Bridge — Admin Dashboard UI/UX & Development 

# 1. ROLE 

Act as a Senior WordPress Plugin Developer, WooCommerce Architect, UI/UX Designer, Dashboard Product Designer, PHP Engineer, and Frontend Developer. 

Your task is to design and implement a beautiful, modern, extremely intuitive administrative dashboard for an existing WordPress plugin called: 

WooCommerce Inventory Bridge 

This dashboard is the administrative control center of the plugin. 

It allows the WooCommerce store owner to monitor, configure, and manage the connection between their WooCommerce store and an Android inventory-management application. 

The dashboard must be simple enough for a non-technical person to understand without documentation. 

The user should be able to understand the status of the entire integration within a few seconds of opening the dashboard. 

IMPORTANT: 

This is an ADMINISTRATIVE dashboard. 

It must only be accessible from the WordPress administration area to authorized users. 

It must NEVER appear in the public website frontend, customer account pages, or WooCommerce customer-facing interfaces. 

--- 

2. DESIGN REFERENCE 

Use the uploaded dashboard screenshot as the primary visual design reference. 

The reference design features: 

- Minimalist SaaS dashboard aesthetic. 

- Soft white and light-gray surfaces. 

- Rounded cards. 

- Clean typography. 

- Generous whitespace. 

- Subtle borders and shadows. 

- Simple icons. 

- Clear information hierarchy. 

- Compact statistics. 

- Activity feeds. 

- Data visualization. 

- Minimal visual clutter. 

Adapt this design language to WooCommerce Inventory Bridge. 

Do not copy the original dashboard's content or irrelevant sections. 

Instead, translate its visual style into an inventory-management and API-monitoring dashboard. 

Visual Identity 

Design direction: 

- Modern SaaS. 

- Premium but approachable. 

- Minimalist. 

- Friendly. 

- Professional. 

- Extremely easy to navigate. 

Suggested visual properties: 

- Background: #F7F8FA 

- Main surfaces: #FFFFFF 

- Primary text: #111827 

- Secondary text: #737373 

- Borders: #E5E7EB 

- Primary accent: #397FE8 

- Success: #22C59A 

- Warning: #F5A623 

- Error: #EF4444 

Use consistent colors and spacing. 

Avoid excessive gradients, unnecessary animations, excessive shadows, and visually noisy elements. 

Use a consistent icon system such as Lucide. 

Typography must support a clean, modern interface. 

The interface must be responsive and usable on desktop, tablet, and mobile. 

--- 

3. DASHBOARD INFORMATION ARCHITECTURE 

Create the following navigation structure inside the WordPress administration menu. 

Main menu: 

Inventory Bridge 

Submenus: 

1. Overview 

2. Products 

3. Inventory 

4. API & Access 

5. API Requests 

6. Synchronization 

7. Activity Logs 

8. Settings 

9. License (Future-ready, disabled or marked as coming soon) 

The main Overview page must be the default landing page. 

Use clear navigation labels and simple icons. 

Do not expose these pages to customers. 

Use WordPress capability checks to restrict access. 

--- 

4. OVERVIEW DASHBOARD 

This is the most important page. 

The Overview page must give the administrator a complete summary of the integration. 

Use a layout inspired by the uploaded reference image: 

- Left sidebar navigation. 

- Main central dashboard. 

- Optional right-side activity panel on sufficiently wide screens. 

- Responsive layout on smaller screens. 

- 4.1 Welcome Header 

Display: 

- Welcome message. 

- Store name. 

- Current date. 

- Connection status. 

- Last synchronization time. 

Example: 

"Welcome back!" 

"Your inventory system is running smoothly." 

Show a compact connection indicator: 

- Connected 

- Disconnected 

- Connection Error 

The status must be based on actual system data, not hardcoded values. 

- 4.2 Main Statistics Cards 

Create a row of attractive statistic cards. 

Required cards: 

Card 1: Total Products 

Display: 

- Total published products. - Total variable products. 

- Total product variations. 

Card 2: Total Inventory 

Display: 

- Total tracked stock units. 

- Products with available stock. 

- Out-of-stock variations. 

Clearly explain whether a figure represents parent products or variation-level stock. 

Do not double-count variable product parent stock. 

Card 3: API Requests 

Display: 

- Total requests. 

- Successful requests. 

- Failed requests. 

- Requests in the selected time range. 

Card 4: Connected Devices 

Display: 

- Registered devices. 

- Active devices. 

- Revoked devices. 

Card 5: Synchronization 

Display: 

- Last successful sync. 

- Pending changes. 

- Failed synchronization operations. 

# Card 6: API Health 

Display: 

- API availability. 

- Authentication status. 

- Recent error count. 

Use simple visual indicators. 

Do not overwhelm the user with too many numbers. 

- 4.3 API Performance Chart 

Create a clean interactive chart showing API activity over time. 

Allow the administrator to select: 

- Last 24 hours. 

- Last 7 days. 

- Last 30 days. 

- Custom date range. 

Chart data: 

- Successful requests. 

- Failed requests. 

- Total requests. 

Use two or three clearly distinguishable chart series. 

Display tooltips when hovering over chart points. 

Use real database records. 

Never generate fake statistics. 

If no records exist, show an attractive empty state. 

- 4.4 Inventory Activity Summary 

Show recent inventory changes. 

Each activity row should display: 

- Product name. 

- Product code / SKU. 

- Variation size. 

- Variation color. 

- Previous stock. 

- New stock. 

- Quantity changed. 

- Operation source. 

- Timestamp. 

Example: 

Nike Air Max 

Black / Size 38 

Stock: 5 → 4 

Source: Android App 

Time: 10:45 AM 

Make the product name clickable to open the corresponding WooCommerce product editing page. 

# 4.5 Recent API Requests 

Display the latest API requests. 

Columns: 

- Request ID. 

- Endpoint. 

- HTTP method. 

- Status code. 

- Execution time. 

- Device. 

- Timestamp. 

- Result. 

Example: 

Endpoint| Method| Result /products| GET| Success /inventory/adjust| POST| Success /products| POST| Failed /sync/changes| GET| Success 

Use status indicators: 

- Green: Successful. 

- Red: Failed. 

- Yellow: Pending. 

- Gray: Cancelled or unknown. 

Provide a "View All Requests" link. 

- 4.6 Recent Activity Feed 

Create a right-side activity panel inspired by the reference image. 

Display recent events: 

- Product created. 

- Product updated. 

- Stock increased. 

- Stock decreased. 

- Price changed. 

- Image uploaded. 

- Device connected. 

- Device revoked. 

- Sync completed. 

- API error occurred. 

Each event should include: 

- Event icon. 

- Event description. 

- Related product or device. 

- Timestamp. 

- Status. 

The activity panel must update using actual stored events. 

--- 

# 5. PRODUCTS OVERVIEW PAGE 

Create a dedicated Products page. 

The administrator must be able to see the general state of WooCommerce products. 

Display: 

- Total products. 

- Simple products. 

- Variable products. 

- Total variations. 

- Published products. 

- Draft products. 

- Out-of-stock products. 

Create a searchable and filterable table. 

Required columns: 

Column| Description Image| Product thumbnail Product Name| WooCommerce product name Product Code| SKU 

WooCommerce ID| Internal product ID Type| Simple / Variable Price| Current price Stock| Current inventory summary Status| Published / Draft Last Updated| Last modification Actions| View / Edit 

For variable products, allow expanding the product row to display its variations. 

Variation details: 

- Variation ID. 

- SKU. 

- Size. 

- Color. 

- Price. 

- Stock quantity. 

- Stock status. 

Include: 

- Search by name. 

- Search by SKU. 

- Search by Product ID. 

- Filter by category. 

- Filter by stock status. 

- Filter by product type. 

- Pagination. 

Data must come from WooCommerce. 

Do not create a duplicate product database. 

--- 

6. INVENTORY OVERVIEW PAGE 

Create a dedicated Inventory management overview. 

The administrator must be able to understand stock conditions immediately. 

Display: 

- Total stock units. 

- In-stock variations. 

- Low-stock variations. 

- Out-of-stock variations. 

- Recent stock adjustments. 

Create a table: 

Product| Variation| SKU| Current Stock| Status| Last Change 

Add filters: 

- Product. 

- Product code. 

- Size. 

- Color. 

- Stock status. 

- Date range. 

- Operation source. 

Support a configurable low-stock threshold. 

Show a clear warning when a variation reaches the configured threshold. 

The administrator must be able to click a row and open its WooCommerce product or variation. 

The dashboard must provide visibility into stock changes without bypassing WooCommerce's native inventory management. 

--- 

7. API & ACCESS MANAGEMENT 

This is one of the most important sections. 

Create a dedicated API & Access page. 

The administrator must be able to understand and control the connection between Android and WooCommerce. 

- 7.1 API Connection Card 

Display: 

- API status. 

- Base API URL. 

- API version. 

- HTTPS status. 

- Authentication status. 

- Last successful request. 

Example: 

API Base URL: 

https://example.com/wp-json/inventory/v1/ 

Provide a Copy button. 

Provide a Test Connection button. 

The Test Connection action must perform a real connection and authentication check. 

- 7.2 API Token Management 

Create a token management interface. 

Display: 

- Token name. 

- Associated device. 

- Token status. 

- Created date. 

- Expiration date. 

- Last used date. 

- Permissions. 

Available actions: 

- Generate token. 

- Revoke token. 

- Refresh token where supported. 

- View token metadata. 

IMPORTANT SECURITY REQUIREMENT: 

Never display stored raw token values. 

Display masked tokens only. 

When generating a new token, show the plaintext token exactly once in a secure confirmation screen and explain that it cannot be retrieved again. 

Require explicit confirmation before revoking a token. 

- 7.3 Device Management 

Display connected Android devices. 

Columns: 

- Device name. 

- Device UUID. 

- User. 

- App version. 

- Connection status. 

- Last active. 

- Registration date. 

- Actions. 

Actions: 

- View device. 

- Revoke device. 

- View device activity. 

A revoked device must immediately lose API access. 

- 7.4 Permissions Management 

Display available API permissions. 

Examples: 

- Read products. 

- Create products. 

- Edit products. 

- Delete products. 

- Read inventory. 

- Adjust inventory. 

- Read prices. 

- Edit prices. 

- Upload images. 

- View activity logs. 

- Manage devices. 

Permissions must be enforced by the backend, not merely hidden in the interface. 

--- 

8. API REQUEST MONITOR 

Create a dedicated API Requests page. 

This page is the request-monitoring center. 

The administrator must be able to see what the Android application is sending to the website. 

Display: 

- Total requests. 

- Successful requests. 

- Failed requests. 

- Average response time. 

- Most frequently used endpoints. 

- Most recent errors. 

Create a request table with: 

- Request ID. 

- Endpoint. 

- HTTP method. 

- Status code. 

- Execution time. 

- Device. 

- User. 

- Timestamp. 

- Result. 

# Filters: 

- Date range. 

- HTTP method. 

- Endpoint. 

- Status. 

- Device. 

- User. 

Clicking a request opens a detailed request-inspection page. 

Request details must include: 

- Request ID. 

- Endpoint. 

- HTTP method. 

- Timestamp. 

- Execution duration. 

- Response status. 

- Device information. 

- Authenticated user. 

- Sanitized request metadata. 

- Sanitized response metadata. 

- Error details when applicable. 

CRITICAL SECURITY: 

Never store or display: 

- Raw authentication tokens. 

- Passwords. 

- Authorization headers. 

- Private credentials. 

- Sensitive personal information. 

- Unredacted confidential payloads. 

Log only the minimum data needed for troubleshooting. 

Request-body logging must be configurable and must redact sensitive fields. 

Provide a configurable log-retention policy. 

--- 

9. SYNCHRONIZATION DASHBOARD 

Create a dedicated Synchronization page. 

The administrator must understand whether Android and WooCommerce are synchronized. 

Display: 

- Sync status. 

- Last successful synchronization. 

- Pending events. 

- Failed events. 

- Last reconciliation. 

- Active devices. 

- Current synchronization cursor. 

Create an event table: 

Event| Entity| Date| Status| Device 

Supported events: 

- product.created 

- product.updated 

- product.deleted 

- variation.created 

- variation.updated 

- variation.deleted 

- stock.updated 

- price.updated 

- media.updated 

Actions: 

- View event. 

- Retry eligible failed processing. 

- Run reconciliation. 

- View synchronization details. 

Provide a clear explanation of synchronization errors. 

Do not provide a retry action that could repeat a non-idempotent operation. 

The dashboard must distinguish between: 

- Event created. 

- Event delivered to a device. 

- Event acknowledged by a device. 

- Event successfully reconciled. 

--- 

# 10. ACTIVITY LOGS 

Create a complete activity history page. 

Track: 

- Product creation. 

- Product updates. 

- Product deletion. 

- Inventory adjustments. 

- Price changes. 

- Image uploads. 

- Device registration. 

- Token revocation. 

- API authentication failures. 

- Synchronization failures. 

- Administrator actions. 

Filters: 

- Activity type. 

- User. 

- Device. 

- Product. 

- Date. 

- Status. 

Each activity record should have: 

- Event ID. 

- Description. 

- Actor. 

- Entity. 

- Previous value where applicable. 

- New value where applicable. 

- Timestamp. 

- Result. 

Logs must be immutable through the normal dashboard interface. 

--- 

11. SETTINGS PAGE 

Create a simple Settings page. 

Organize settings into clear sections. 

General 

- Enable / Disable API. 

- API version information. 

- Store connection information. 

Inventory 

- Low-stock threshold. 

- Prevent negative stock. 

- Inventory operation settings. 

- Offline conflict policy information. 

# Synchronization 

- Enable scheduled reconciliation. 

- Reconciliation interval. 

- Event retention. 

- Maximum batch size. 

# Security 

- Token expiration. 

- Rate limits. 

- Device access settings. 

- Request logging settings. 

# Maintenance 

- Database schema version. 

- Last database migration. 

- Cleanup operations. 

- Diagnostic information. 

Use clear descriptions for every setting. 

Do not expose dangerous configuration options without confirmation. 

--- 

# 12. FUTURE LICENSE SYSTEM READINESS 

A future commercial licensing system may be added to WooCommerce Inventory Bridge. 

Do not implement the licensing server or billing system in this development task. 

However, design the dashboard and internal architecture so that licensing can be introduced later. 

Reserve a License navigation item. 

Display a simple placeholder: 

"License management will be available in a future version." 

The architecture must allow future license states such as: 

- Active. 

- Trial. 

- Expired. 

- Suspended. 

- Unlicensed. 

Do not block existing API functionality based on a fake or hardcoded license status. 

Do not introduce unnecessary external licensing dependencies. 

--- 

13. UI/UX REQUIREMENTS 

The dashboard must be exceptionally easy to understand. 

Follow these rules: 

1. One screen should communicate the most important system information. 

2. Avoid technical terminology where a simpler label works. 

3. Use descriptive tooltips for technical terms. 

4. Use consistent icons. 

5. Keep important actions visible. 

6. Use confirmation dialogs for destructive operations. 

7. Provide helpful empty states. 

8. Provide clear success and error messages. 

9. Use skeleton loaders when data is loading. 

10. Avoid unnecessary page reloads. 

11. Provide responsive layouts. 

12. Use accessible contrast and readable typography. 

Do not make the dashboard look like a complex developer console. 

It should feel like a premium SaaS application. 

The target user is a store owner, not a software engineer. 

--- 

14. TECHNICAL IMPLEMENTATION REQUIREMENTS 

The dashboard must integrate with the existing WooCommerce Inventory Bridge architecture. 

Do not rebuild the plugin backend. 

Do not duplicate business logic. 

Use the existing services: 

- ProductService. 

- VariationService. 

- StockService. 

- PricingService. 

- MediaService. 

- Authentication. 

- DeviceManager. 

- SyncManager. 

- ChangeLog. 

- ActivityLogger. 

If a required service or database table does not exist, identify the missing component and implement it through the existing modular architecture. 

WordPress Integration 

- Register admin menu using WordPress APIs. 

- Use proper capability checks. 

- Restrict all admin pages to authorized administrators. 

- Use WordPress Settings API where appropriate. 

- Use admin-specific asset loading. 

- Use WordPress REST API for asynchronous dashboard data. 

- Use WordPress nonces for relevant browser requests. 

- Use prepared database queries. 

- Escape output. 

- Sanitize inputs. 

- Follow WordPress coding standards. 

Frontend 

Prefer: 

- React with WordPress-compatible integration, if the existing build system supports it. 

- Otherwise, use lightweight vanilla JavaScript. 

- Use a consistent icon library. 

- Use a lightweight chart library if necessary. 

Do not introduce a large frontend framework without justification. 

Do not load dashboard JavaScript and CSS on public website pages. 

# Performance 

- Load dashboard data asynchronously. 

- Use pagination. 

- Avoid loading all activity logs at once. 

- Use efficient aggregation queries. 

- Cache appropriate read-only summary metrics. 

- Invalidate caches when relevant events occur. 

- Avoid excessive database queries. 

- Do not use frequent polling without a clear need. 

--- 

# 15. DASHBOARD DATA INTEGRITY 

All dashboard statistics must come from real sources. 

Examples: 

- Product counts from WooCommerce. 

- Stock values from WooCommerce. 

- API request counts from request logs. 

- Device counts from device records. 

- Activity information from Activity Logs. 

- Sync statistics from Change Log and Sync State. 

Never use mock data in production. 

During development, mock data may be used only in isolated visual previews. 

Clearly distinguish: 

- No data available. 

- No activity recorded. 

- Data loading. 

- Connection failure. 

- API disabled. 

Do not show zero for a metric when the system could not retrieve its value. 

--- 

16. IMPLEMENTATION PHASES 

Implement this dashboard incrementally. 

Phase 1: UI Foundation 

- Admin menu. 

- Navigation. 

- Dashboard layout. 

- Visual components. 

- Responsive design. 

- Empty states. 

Phase 2: Overview Integration 

- Product statistics. 

- Inventory statistics. 

- API statistics. 

- Device statistics. 

- API chart. 

- Recent activity. 

Phase 3: API & Access 

- API status. 

- Token management. 

- Device management. 

- Permissions. 

Phase 4: Products & Inventory 

- Product overview. - Variation overview. - Inventory overview. 

- Search and filters. 

Phase 5: Monitoring 

- API request monitor. 

- Request detail view. 

- Activity logs. 

- Error inspection. 

Phase 6: Synchronization & Settings 

- Sync dashboard. 

- Event monitoring. - Reconciliation controls. 

- General settings. 

- Security settings. 

Phase 7: Production QA 

- Permission testing. 

- Security testing. 

- Responsive testing. 

- Data integrity testing. 

- Performance testing. 

- WordPress compatibility. 

- WooCommerce compatibility. 

After each phase, provide a report containing: 

- Implemented features. 

- Modified files. 

- Database dependencies. 

- Test results. 

- Known issues. 

- Remaining work. 

Do not proceed to the next phase until the current phase passes its acceptance tests. 

--- 

# 17. FINAL ACCEPTANCE CRITERIA 

The dashboard is complete only when: 

- It appears exclusively in the WordPress admin area. 

- It is accessible only to authorized users. 

- It matches the visual direction of the supplied reference. 

- It displays real WooCommerce product statistics. 

- It displays real inventory statistics. 

- It displays actual API request statistics. 

- It displays registered Android devices. 

- It supports secure token management. 

- It shows recent product changes. 

- It shows inventory activity. 

- It provides request inspection. 

- It displays synchronization status. 

- It supports administrative settings. 

- It contains no fake production data. 

- It works on desktop and mobile. 

- It does not interfere with the public WooCommerce storefront. 

- It does not duplicate existing backend logic. 

- It does not expose authentication secrets. 

- It passes the relevant automated tests. 

--- 

FINAL INSTRUCTION 

Build this dashboard as a premium, minimalist, easy-to-use administrative control center for WooCommerce Inventory Bridge. 

Use the uploaded screenshot as the visual reference. 

Prioritize simplicity, clarity, accessibility and functional correctness. 

The administrator must be able to understand the status of the entire inventory integration without needing technical knowledge. 

Do not redesign the underlying API architecture. 

Do not modify existing product or inventory business logic unless required for proper dashboard integration. 

Start by inspecting the existing plugin codebase and identifying which services, tables and endpoints are already available. 

Produce a short implementation plan before changing files. 

Then implement the dashboard phase by phase. 

The final result must be a fully functional WordPress admin dashboard, not merely a static UI mockup. 

ADDITIONAL MASTER MODULES 

Advanced Monitoring & Product Intelligence 

These three modules are mandatory, fully functional components of WooCommerce Inventory Bridge. 

They must be integrated into the existing architecture, database, API, and administrative dashboard. 

They are not optional UI elements or visual placeholders. 

--- 

MODULE 1: API REQUEST INSPECTOR 

Create a dedicated API Request Inspector. 

Objective 

Give the store administrator complete visibility into communication between the Android application and WooCommerce. 

# Request Monitoring 

Record the following information for every API request: 

- Unique Request ID. 

- Endpoint. 

- HTTP method. 

- Request timestamp. 

- Response timestamp. 

- Execution duration. 

- HTTP response code. 

- Success or failure status. 

- Authenticated user. 

- Device ID. 

- Request correlation ID. 

- Associated product ID, when applicable. 

- Error code and sanitized error message. 

# Request Details 

When the administrator opens a request, display: 

# Request Information 

- Request ID. 

- Endpoint. 

- HTTP method. 

- Execution time. 

- Device information. 

- Authenticated user. 

# Request Payload 

- Sanitized request parameters. 

- Product identifiers. 

- Variation identifiers. 

- Stock adjustment information. 

- Price update information. 

- Product creation metadata. 

# Response Information 

- HTTP status. 

- Response body (sanitized). 

- Processing result. 

- Error details. 

- Execution duration. 

# Request Filters 

Support filtering by: 

- Date range. 

- Endpoint. 

- HTTP method. 

- Status. 

- Device. 

- Product ID. 

- Error type. 

# Advanced Features 

- Search by Request ID. 

- Copy Request ID. 

- Export filtered request logs. 

- Identify frequently failing endpoints. 

- Identify slow API operations. 

- Display request success rate. 

- Display average response time. 

# Security 

Never store raw API tokens, passwords, authorization headers, or other authentication secrets. 

Redact sensitive fields before persistence. 

Use configurable log retention and avoid storing unnecessary personal data. 

--- 

# MODULE 2: LIVE SYSTEM HEALTH 

Create a dedicated System Health monitoring module. 

Objective 

Allow the administrator to understand whether the entire Inventory Bridge integration is functioning correctly. 

# Health Dashboard 

Display independent health indicators for: 

1. WordPress connectivity. 

2. WooCommerce availability. 

3. Inventory Bridge REST API. 

4. API authentication. 

5. Android device connectivity. 

6. Synchronization engine. 

7. Scheduled reconciliation. 

8. Database availability. 

9. Background processing. 

10. Recent API error rate. 

# Status Indicators 

Use the following states: 

- Healthy. 

- Warning. 

- Error. 

- Offline. 

- Unknown. 

Never show a component as healthy unless its status has been verified. 

# Connection Monitoring 

Display: 

- Last successful Android request. 

- Last successful authenticated request. 

- Last successful synchronization. 

- Last reconciliation. 

- Last device activity. 

- Most recent system error. 

Distinguish between a device being registered, recently active, and currently connected. 

Do not claim real-time connectivity based only on device registration. 

# Health History 

Store health events and significant state transitions. 

Allow administrators to inspect: 

- When an issue started. 

- When it was detected. 

- Which component was affected. 

- Error description. 

- Whether the issue was resolved. 

- Resolution timestamp. 

Diagnostics 

Provide a Run Diagnostics action. 

The diagnostic system should check: 

- REST API availability. 

- Authentication configuration. 

- Required database tables. 

- WooCommerce compatibility. 

- Required WordPress capabilities. 

- Background job configuration. 

- Synchronization configuration. 

- Database schema version. 

Display diagnostic results with understandable explanations and recommended corrective actions. 

Never expose sensitive credentials in diagnostic output. 

# Alerts 

Display visible dashboard warnings for: 

- Repeated API authentication failures. 

- High API error rates. 

- Failed synchronization. 

- Database errors. 

- Background processing failures. 

- Disconnected or inactive devices. 

Avoid excessive polling. 

Use scheduled health checks and event-driven status updates where possible. 

--- 

MODULE 3: PRODUCT ACTIVITY TIMELINE 

Create a complete activity history for every WooCommerce product. 

# Objective 

Allow the administrator to open any product and understand everything that has happened to it since its creation. 

# Product Timeline 

Add a Product Activity Timeline section to the product detail view. 

Record the following events: 

- Product created. 

- Product information updated. 

- Product code changed. 

- Product price changed. 

- Product description changed. 

- Product image uploaded. 

- Product image removed. 

- Product published. 

- Product unpublished. 

- Product deleted. 

- Variation created. 

- Variation updated. 

- Variation deleted. 

- Variation stock increased. 

- Variation stock decreased. 

- Variation price changed. 

- Variation attributes changed. 

# Inventory Change Details 

For every stock adjustment, record: 

- Product ID. 

- Variation ID. 

- Product name. 

- SKU. 

- Size. 

- Color. 

- Previous stock quantity. 

- New stock quantity. 

- Quantity difference. 

- Operation type. 

- Operation source. 

- User or device responsible. 

- Timestamp. - Associated API Request ID. 

Example: 

Product: Nike Air Max Variation: Black / Size 38 Previous stock: 5 New stock: 4 Change: -1 Source: Android Application 

Request ID: [Associated Request ID] 

Time: [Actual Timestamp] 

Price History 

For every price change, record: 

- Previous regular price. 

- New regular price. 

- Previous sale price. 

- New sale price. 

- Associated product or variation. 

- Source of modification. 

- Actor. 

- Timestamp. 

Image History 

Record image upload and removal events. 

Store relevant attachment IDs and product associations. Do not duplicate image files unnecessarily. 

# Timeline Interface 

Display events in chronological order. 

Include: 

- Event icon. 

- Event description. 

- Previous value. 

- New value. 

- Actor. 

- Source. 

- Timestamp. 

- Related API Request ID. 

Allow filtering by: 

- Event type. 

- Date range. 

- Device. 

- User. 

- Variation. 

Provide a link from each relevant event to its API Request Inspector entry. 

Data Integrity 

Product Activity Timeline must be generated from actual recorded events. 

Do not infer historical values from current WooCommerce data. 

Capture before-and-after values at the time of each operation. 

All inventory modifications performed through Inventory Bridge must create corresponding activity records. 

Where practical, integrate with WooCommerce hooks to capture relevant changes made directly through the WordPress administration interface or other WooCommerce operations. 

Clearly distinguish events originating from: 

- Android Application. 

- WordPress Administration. 

- WooCommerce Orders. 

- External API. 

- System Synchronization. 

--- 

CROSS-MODULE INTEGRATION 

These three modules must share a common event and correlation architecture. 

Every relevant operation should be traceable across the system. 

Example: 

1. Android sends a request to decrease Size 38 stock. 

2. API Request Inspector records the incoming request. 

3. Authentication verifies the device and permissions. 

4. Inventory Service processes the stock adjustment. 

5. WooCommerce updates the actual variation stock. 

6. Product Activity Timeline records the previous and new quantities. 

7. Synchronization Engine records the corresponding change event. 

8. System Health updates relevant operational metrics. 

9. The API response is returned to Android. 

All related records should reference the same correlation ID or request ID where appropriate. 

Important Architecture Requirements 

- Use a shared event logging service. 

- Use consistent event identifiers. 

- Use database transactions where appropriate. 

- Preserve idempotency for retryable operations. 

- Do not create duplicate activity records when processing retries. 

- Keep request logs separate from product activity records. 

- Avoid excessive database writes. 

- Implement configurable retention policies. 

- Use indexed database columns for frequently queried fields. 

- Protect logs against unauthorized modification. 

- Ensure all dashboard data is retrieved through authorized backend services. 

--- 

NEW DASHBOARD NAVIGATION 

Update the existing dashboard navigation to include: 

- Overview 

- Products 

- Inventory 

- API & Access 

- API Requests 

- System Health 

- Synchronization 

- Activity Logs 

- Settings 

- License (Coming Soon) 

Product Activity Timeline must also be accessible directly from each product's detail view. 

--- 

NEW ACCEPTANCE CRITERIA 

The implementation is not complete until: 

1. An administrator can inspect an individual API request. 

2. Request details show sanitized request and response information. 

3. The dashboard accurately reports system health. 

4. Diagnostics execute real checks. 

5. Health warnings reflect actual system conditions. 

6. Every Inventory Bridge stock adjustment generates a product activity event. 

7. Product timelines display actual before-and-after values. 

8. API requests can be traced to corresponding product activity events. 

9. Failed operations are distinguishable from successful operations. 

10. Retention and security policies are enforced. 

11. All modules work with the existing WooCommerce Inventory Bridge architecture. 

Implement these modules as permanent parts of the product architecture, not temporary debugging utilities. 


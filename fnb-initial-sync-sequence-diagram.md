# FNB Initial Synchronization Flow - Sequence Diagram

## Mermaid Diagram

```mermaid
sequenceDiagram
    participant User as User (Iframe)
    participant MS as Merchant Service
    participant FNB as FNB API
    participant DB as Database
    participant Kafka as Kafka Topics
    participant FSS as FNB Sync Service

    User->>MS: Click "Website của tôi"
    MS->>MS: GET api/v2/merchants/fnb/overview
    
    Note over MS,FNB: Lấy thông tin cơ bản
    MS->>FNB: GET my-kiot/connection (Bán hàng trực tuyến)
    FNB-->>MS: Return connection info
    MS->>FNB: GET my-kiot/connection (Bán tại cửa hàng)
    FNB-->>MS: Return connection info
    
    MS->>DB: Check is_first_synced in merchant_branches
    
    alt is_first_synced = false
        Note over MS,FNB: Đồng bộ lần đầu
        MS->>FNB: PUT my-kiot/connection/{id}/pricebook (Web Order)
        FNB-->>MS: Success
        MS->>FNB: PUT my-kiot/connection/{id}/pricebook (Emenu)
        FNB-->>MS: Success
        
        par FNB publishes event (a)
            FNB->>Kafka: Publish to external_fnb-sync-event
        and Merchant Service continues
            MS->>DB: Update merchant_branches<br/>(web_order_price_formula_id,<br/>emenu_price_formula_id)
            MS->>Kafka: Publish to internal_v2.fnb.table.re-sync (b)
            MS->>DB: Update is_first_synced = true
        end
    end
    
    alt current_step_onboarding = 6
        MS->>DB: Update merchant_branches<br/>(is_active, is_web_order_active,<br/>web_order_slug)
    end
    
    MS-->>User: Return status (Bán hàng trực tuyến,<br/>Bán tại cửa hàng)
    
    Note over FSS,Kafka: Xử lý bất đồng bộ - Luồng sản phẩm (sau a)
    FSS->>Kafka: Consumer external_fnb-sync-event
    activate FSS
    FSS->>Kafka: Publish to internal_v2.fnb.product.change.all
    FSS->>Kafka: Consumer internal_v2.fnb.product.change.all
    
    par Lấy dữ liệu sản phẩm
        FSS->>FNB: GET my-kiot/menu
        FNB-->>FSS: Return products
        FSS->>FNB: GET my-kiot/categories
        FNB-->>FSS: Return categories
    and Lấy dữ liệu local
        FSS->>DB: Query products table
        DB-->>FSS: Return products
        FSS->>DB: Query product_categories table
        DB-->>FSS: Return categories
    end
    
    FSS->>FSS: So sánh dữ liệu
    FSS->>DB: Delete categories không còn trên FNB
    FSS->>DB: Update products<br/>(is_web_order/is_emenu = false)
    FSS->>DB: Upsert product_categories
    FSS->>DB: Upsert products
    deactivate FSS
    
    Note over FSS,Kafka: Xử lý bất đồng bộ - Luồng bàn (sau b)
    FSS->>Kafka: Consumer internal_v2.fnb.table.re-sync
    activate FSS
    
    par Lấy dữ liệu bàn
        FSS->>FNB: GET my-kiot/table
        FNB-->>FSS: Return tables
    and Lấy dữ liệu local
        FSS->>DB: Query merchant_locations table
        DB-->>FSS: Return locations
    end
    
    FSS->>FSS: So sánh dữ liệu
    FSS->>DB: Delete merchant_locations<br/>không khớp với FNB
    FSS->>DB: Upsert merchant_locations
    deactivate FSS
```

## PlantUML Alternative

```plantuml
@startuml FNB Initial Sync Flow

actor "User\n(Iframe)" as User
participant "Merchant\nService" as MS
participant "FNB API" as FNB
database "Database" as DB
queue "Kafka\nTopics" as Kafka
participant "FNB Sync\nService" as FSS

User -> MS: Click "Website của tôi"
MS -> MS: GET api/v2/merchants/fnb/overview

note over MS,FNB: Lấy thông tin cơ bản
MS -> FNB: GET my-kiot/connection\n(Bán hàng trực tuyến)
FNB --> MS: Return connection info
MS -> FNB: GET my-kiot/connection\n(Bán tại cửa hàng)
FNB --> MS: Return connection info

MS -> DB: Check is_first_synced\nin merchant_branches

alt is_first_synced = false
    note over MS,FNB: Đồng bộ lần đầu
    MS -> FNB: PUT my-kiot/connection/{id}/pricebook\n(Web Order)
    FNB --> MS: Success
    MS -> FNB: PUT my-kiot/connection/{id}/pricebook\n(Emenu)
    FNB --> MS: Success
    
    par FNB publishes event (a)
        FNB -> Kafka: Publish to\nexternal_fnb-sync-event
    else Merchant Service continues
        MS -> DB: Update merchant_branches\n(web_order_price_formula_id,\nemenu_price_formula_id)
        MS -> Kafka: Publish to\ninternal_v2.fnb.table.re-sync (b)
        MS -> DB: Update is_first_synced = true
    end
end

alt current_step_onboarding = 6
    MS -> DB: Update merchant_branches\n(is_active, is_web_order_active,\nweb_order_slug)
end

MS --> User: Return status\n(Bán hàng trực tuyến,\nBán tại cửa hàng)

== Xử lý bất đồng bộ - Luồng sản phẩm (sau a) ==

FSS -> Kafka: Consumer\nexternal_fnb-sync-event
activate FSS
FSS -> Kafka: Publish to\ninternal_v2.fnb.product.change.all
FSS -> Kafka: Consumer\ninternal_v2.fnb.product.change.all

par Lấy dữ liệu sản phẩm
    FSS -> FNB: GET my-kiot/menu
    FNB --> FSS: Return products
    FSS -> FNB: GET my-kiot/categories
    FNB --> FSS: Return categories
else Lấy dữ liệu local
    FSS -> DB: Query products table
    DB --> FSS: Return products
    FSS -> DB: Query product_categories table
    DB --> FSS: Return categories
end

FSS -> FSS: So sánh dữ liệu
FSS -> DB: Delete categories\nkhông còn trên FNB
FSS -> DB: Update products\n(is_web_order/is_emenu = false)
FSS -> DB: Upsert product_categories
FSS -> DB: Upsert products
deactivate FSS

== Xử lý bất đồng bộ - Luồng bàn (sau b) ==

FSS -> Kafka: Consumer\ninternal_v2.fnb.table.re-sync
activate FSS

par Lấy dữ liệu bàn
    FSS -> FNB: GET my-kiot/table
    FNB --> FSS: Return tables
else Lấy dữ liệu local
    FSS -> DB: Query merchant_locations table
    DB --> FSS: Return locations
end

FSS -> FSS: So sánh dữ liệu
FSS -> DB: Delete merchant_locations\nkhông khớp với FNB
FSS -> DB: Upsert merchant_locations
deactivate FSS

@enduml
```

## Flow Description

### Main Flow
1. **User Interaction**: User clicks "Website của tôi" button in Iframe
2. **Get Overview**: Merchant Service calls GET api/v2/merchants/fnb/overview
3. **Fetch Connection Info**: Calls 2 GET my-kiot/connection APIs to FNB

### First Sync Flow (is_first_synced = false)
4. **Sync Pricebooks**: Calls 2 PUT my-kiot/connection/{id}/pricebook APIs
5. **Event Publishing**: 
   - FNB publishes to `external_fnb-sync-event` (point a)
   - Merchant Service publishes to `internal_v2.fnb.table.re-sync` (point b)
6. **Update Database**: Updates merchant_branches with formula IDs and sets is_first_synced = true

### Onboarding Step 6
7. **Update Branch Settings**: If current_step_onboarding = 6, updates branch activation settings

### Async Processing - Product Sync (after point a)
8. **Product Event Flow**:
   - FNB Sync Service consumes `external_fnb-sync-event`
   - Publishes to `internal_v2.fnb.product.change.all`
   - Consumes `internal_v2.fnb.product.change.all`
9. **Fetch Product Data**: Gets menu and categories from FNB + local DB
10. **Sync Products**: Compares, deletes obsolete categories, updates and upserts products

### Async Processing - Table Sync (after point b)
11. **Table Event Flow**: FNB Sync Service consumes `internal_v2.fnb.table.re-sync`
12. **Fetch Table Data**: Gets tables from FNB + local DB
13. **Sync Tables**: Compares, deletes mismatched data, upserts merchant_locations

## Key Points
- **(a)** and **(b)** represent parallel async processing triggers
- Two independent async flows run concurrently after initial sync
- Product sync handles both "Bán hàng trực tuyến" and "Bán tại cửa hàng"
- Table sync handles merchant location synchronization

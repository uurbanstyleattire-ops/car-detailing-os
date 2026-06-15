# Car Detailing OS - Appsmith Logic & Queries

This folder contains the core logic for the Appsmith application. When you connect Appsmith to this repository, use these queries to build your pages.

## 1. Page: Check-In (Inbound Form)

### Data Source: MariaDB (mariadb:3306)

#### Query: `get_customers`
```sql
SELECT id, name, phone, email FROM customers ORDER BY name ASC;
```

#### Query: `get_vehicles_by_customer`
```sql
SELECT id, CONCAT(make, ' ', model, ' [', license_plate, ']') as label 
FROM vehicles 
WHERE customer_id = {{sel_customer.selectedOptionValue}};
```

#### Query: `create_job`
```sql
INSERT INTO jobs (vehicle_id, job_date, description, total_cost, status)
VALUES (
  {{sel_vehicle.selectedOptionValue}}, 
  {{dt_inbound_date.formattedDate}}, 
  {{inp_inbound_desc.text}}, 
  {{inp_inbound_cost.text}}, 
  'pending'
);
SELECT LAST_INSERT_ID() as id;
```

### JS Object: `CheckInLogic`
```javascript
export default {
    async processCheckIn() {
        // 1. Save to DB
        const result = await create_job.run();
        const jobId = result[0].id;
        
        // 2. Trigger n8n Receipt
        const response = await fetch("http://detailing-n8n:5678/webhook/inbound-checkin", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({ jobId: jobId })
        });
        
        if (response.ok) {
            const data = await response.json();
            showAlert("Check-in successful! Job #" + jobId, "success");
            if (data.receipt_url) {
                navigateTo(data.receipt_url, {}, 'NEW_WINDOW');
            }
        } else {
            showAlert("Job created, but receipt failed.", "warning");
        }
    }
}
```

## 2. Page: Inventory Management

#### Query: `get_inventory`
```sql
SELECT * FROM inventory ORDER BY quantity ASC;
```

#### Query: `update_stock`
```sql
UPDATE inventory SET quantity = {{inp_new_quantity.text}} WHERE id = {{tbl_inventory.selectedRow.id}};
```

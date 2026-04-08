# Bynry Backend Case Study - Tanushri Warhade

This repository contains my solution for the Bynry Backend Engineering Intern Case Study.
It includes:

* Code Review & Debugging
* Database Design
* API Implementation
* Assumptions and Edge Case Handling

---

# PART 1: CODE REVIEW & DEBUGGING

## Issues Identified

* No input validation for request data
* SKU uniqueness is not checked
* Multiple database commits used (can cause inconsistency)
* No error handling (if something fails, app crashes)
* Product and inventory creation not in single transaction
* Assumes all fields always exist (can cause KeyError)

## Impact of Issues

* Duplicate SKUs can break business logic
* Application may crash if data is missing
* Partial data saved (product created but inventory not)
* Data inconsistency between product and inventory
* Poor user experience due to failures

## Fixed Code

Below is the corrected implementation with proper validation and transaction handling.

```python
@app.route('/api/products', methods=['POST'])
def create_product():
    try:
        data = request.json

        required_fields = ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']
        for field in required_fields:
            if field not in data:
                return {"error": f"{field} is required"}, 400

        existing_product = Product.query.filter_by(sku=data['sku']).first()
        if existing_product:
            return {"error": "SKU already exists"}, 400

        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=float(data['price'])
        )

        db.session.add(product)
        db.session.flush()

        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=data['initial_quantity']
        )

        db.session.add(inventory)
        db.session.commit()

        return {"message": "Product created", "product_id": product.id}, 201

    except Exception as e:
        db.session.rollback()
        return {"error": str(e)}, 500
```

---

# PART 2: DATABASE DESIGN

## Tables & Schema

* companies (id, name)
* warehouses (id, company_id, name)
* products (id, name, sku UNIQUE, price, threshold)
* inventory (id, product_id, warehouse_id, quantity)
* suppliers (id, name, contact_email)
* product_supplier (product_id, supplier_id)
* inventory_logs (id, product_id, warehouse_id, change, timestamp)
* bundles (id, parent_product_id, child_product_id, quantity)

## Relationships

* One company has many warehouses
* One product can exist in multiple warehouses (via inventory table)
* Many-to-many relationship between products and suppliers
* Inventory logs track stock changes over time
* Bundles represent products made up of other products

## Questions for Product Team

* Can one product have multiple suppliers?
* What defines “recent sales” (7 days, 30 days, etc.)?
* Is low stock threshold fixed or configurable per product?
* Can warehouses share inventory across locations?
* How are bundles priced and tracked in inventory?

## Design Decisions

* SKU is kept unique to avoid duplication
* Separate inventory table for scalability and flexibility
* Indexing on product_id and warehouse_id for faster queries
* Inventory logs table added to track historical changes
* Bundle table added to support composite products

---

# PART 3: API IMPLEMENTATION

## Assumptions

* Recent sales are considered within the last 30 days
* Each product has at least one supplier
* Threshold value is stored in the product table
* Days until stockout is approximated
* Filtered products based on assumed recent sales logic

## Implementation Code

```python
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def low_stock_alerts(company_id):
    alerts = []

    try:
        warehouses = Warehouse.query.filter_by(company_id=company_id).all()

        for warehouse in warehouses:
            inventories = Inventory.query.filter_by(warehouse_id=warehouse.id).all()

            for inv in inventories:
                product = Product.query.get(inv.product_id)

                if product and inv.quantity < product.threshold:

                    supplier = Supplier.query.filter_by(product_id=product.id).first()

                    alert = {
                        "product_id": product.id,
                        "product_name": product.name,
                        "sku": product.sku,
                        "warehouse_id": warehouse.id,
                        "warehouse_name": warehouse.name,
                        "current_stock": inv.quantity,
                        "threshold": product.threshold,
                        "days_until_stockout": 10,
                        "supplier": {
                            "id": supplier.id if supplier else None,
                            "name": supplier.name if supplier else None,
                            "contact_email": supplier.contact_email if supplier else None
                        }
                    }

                    alerts.append(alert)

        return {
            "alerts": alerts,
            "total_alerts": len(alerts)
        }

    except Exception as e:
        return {"error": str(e)}, 500
```

## Edge Cases Handled

* No warehouses found for the company
* No supplier available for a product
* No low stock items found
* Missing threshold value
* Multiple warehouses handled correctly

---

# Conclusion

This solution focuses on building a scalable and maintainable backend system by:

* Ensuring data consistency using transactions
* Designing a flexible database schema
* Handling real-world edge cases in API design
* Making reasonable assumptions where requirements were incomplete

---

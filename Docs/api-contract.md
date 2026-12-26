
# StockFlow - API Contract

## 1. Purpose

This document defines how Laravel communicates with the C++ inventory analysis engine.

The communication uses JSON.

## 2. Communication Flow

1. Laravel retrieves product information from MySQL.
2. Laravel prepares the inventory data.
3. Laravel sends a JSON request to the C++ executable.
4. C++ processes the data.
5. C++ returns a JSON response.
6. Laravel sends the results to React.

## 3. Request Format

Laravel sends the following JSON structure:

```json
{
  "action": "analyze_inventory",
  "products": [
    {
      "id": 1,
      "name": "Keyboard",
      "quantity": 5,
      "minimum_stock": 10,
      "unit_price": 150.00
    }
  ]
}
```

## 4. Response Format

C++ returns the following JSON structure:

```json
{
  "success": true,
  "data": {
    "total_products": 1,
    "total_quantity": 5,
    "total_inventory_value": 750.00,
    "low_stock_count": 1,
    "low_stock_products": [
      {
        "id": 1,
        "status": "low_stock",
        "recommended_restock": 15
      }
    ]
  },
  "error": null
}
```

## 5. Calculation Rules

- Total products = number of products.
- Total quantity = sum of all product quantities.
- Inventory value = quantity × unit price.
- Low stock = quantity greater than zero and less than or equal to minimum stock.
- Out of stock = quantity equals zero.
- Restock target = minimum stock × 2.
- Recommended restock = restock target − current quantity, with a minimum result of zero.

## 6. Validation Rules

- Product IDs must be unique.
- Quantity must be zero or greater.
- Minimum stock must be zero or greater.
- Unit price must be zero or greater.
- An empty products array is valid.

## 7. Error Handling

- Invalid JSON must be rejected.
- Missing required fields must be reported.
- Invalid product values must be rejected.
- The C++ engine writes error details to stderr.
- Standard output must contain only the JSON response.

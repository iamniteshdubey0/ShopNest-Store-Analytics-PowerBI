# DAX measures

Extracted from the supplied Power BI template. Not independently executed.

## Total Revenue

```dax
Total Revenue = SUM(order_items[price])
```

## Total Orders

```dax
Total Orders = DISTINCTCOUNT(orders[order_id])
```

## Delayed Orders

```dax
Delayed Orders = CALCULATE([Total Orders], orders[Delivery Status] = "Delayed")
```

## Early Orders

```dax
Early Orders = CALCULATE([Total Orders], orders[Delivery Status] = "Early")
```

## On-Time Orders

```dax
On-Time Orders = CALCULATE([Total Orders], orders[Delivery Status] = "On Time")
```

## Delay %

```dax
Delay % = DIVIDE([Delayed Orders],[Total Orders],0)
```

## Test Orders_1

```dax
Test Orders_1 = COUNTROWS(orders)
```

## Delayed Orders by Category

```dax
Delayed Orders by Category = VAR CategoryOrderIDs =
    VALUES(order_items[order_id])
RETURN
    CALCULATE(
        [Delayed Orders],
        TREATAS(
            CategoryOrderIDs,
            Orders[order_id]
        )
    )
```

## Orders by Category

```dax
Orders by Category = VAR CategoryOrderIDs =
    VALUES(order_items[order_id])
RETURN
    CALCULATE(
        [Total Orders],
        TREATAS(
            CategoryOrderIDs,
            Orders[order_id]
        )
    )
```

## Delay % by Category

```dax
Delay % by Category = DIVIDE(
    [Delayed Orders by Category],
    [Orders by Category],
    0
)
```

## Payment Orders

```dax
Payment Orders = DISTINCTCOUNT(order_payments[order_id])
```

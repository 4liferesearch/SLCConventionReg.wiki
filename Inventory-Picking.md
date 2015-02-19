### There are 3 Inventory Tiers (Physical Locations in which inventory can be pulled): 

* Tier 1: Physically located inside of each U (Cell) that containes 16 computers and DS reps 

* Tier 2: Physically located outside of the U but two U's share one Tier 2 location. Tier 2 may contain the same inventory as Tier 1 - Jerry and Jarrod will decide that. 

* Tier 3: Physically located in the main distribution area. There is only one Tier 3 location. Tier 3 contains the same inventory as Tier 1 and Tier 2

### There are 4 Criterion for orders placed at convention 

* Criteria 1: All products on an order placed are in the Tier 1 location AND the total bottle count is less than 25 (this bottle count will be configurable) 

* Criteria 2: Contains products that are found in Tier 2 and may contain products in Tier 1 but doesn't contain any products that are only in Tier 3 AND the total bottle count is less than 25 

* Criteria 3: Contains products that are only found in Tier 3 OR the total bottle count is greater or equal to 25 

* Criteria 4: The order has a total bottle count of 400 or more

### Printing of Invoices and Logistics of Posted and Shipped status 

When an order is Posted, The criteria above is used to determine what Tier and Criteria applies to the order. The order prints 2 copies of the invoice/picklist out to the default printer for that rep and displays the Tier and Criteria in a prominent place on the invoice.

* If the order is Criteria 1 or 2, 

  – The DS rep will make a determination to pull the products themselves or hands it to a distribution employee.

  – In IDM, we show a form when the order is posted (not a dialog so it can stay up even if they move on to another distributor). 

  – The form will show the DistID, Name, OrderID, LP Total, and Post Amount and then show them two buttons. 

    ∗ The first button says "I gave the distributor their product". 

    ∗ The second button says, "I gave an order picker the invoice". 

    ∗ When they click on either button, we set the order to "Shipped' and give it a Ship Date. 

    ∗ We also need to somehow store which option they chose (another table maybe? Dave, Martin, and Andy to figure that out)

* If the order is Criteria 3 or 4,

  – we leave the order in Posted status and don't prompt them for anything. 

  – The rep hands the invoice to a runner and lets the distributor know that the runner will get their products and meet them at the table 

    ∗ (if it's criteria 4, we may ask them to come back at a different time). 

  – When the runner brings them the product, they will mark the order as shipped either using an iTouch or using a scanner with a computer or thin client that's set up at the table.

### Reporting set up by IT: 

* We need to provide a report that shows all orders in Posted status with 

  – the DistID, 

  – Name, 

  – OrderID, 

  – Bill Country, 

  – Order Total, 

  – PostedDate 

* We need to provide a report that shows the products most ordered to determine if we need to move products to different tiers

### Distribution Inventory setup: 

* Distribution will set up Zones (Tiers) and Bins for the products. The Bin will always be the same for a given product regardless of what Zone or Tier it's in.
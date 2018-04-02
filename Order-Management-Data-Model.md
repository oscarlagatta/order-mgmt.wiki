# Order Management Data Model (DATABASE)
* Countries
* * Divisions
* Currencies
* Company
* * Banks
* * * Bank Movements (Payments and Collections)
* * Warehouses
* * * Warehouse movements
* * Payment Methods
* * Payment Terms
* * Divisions
* * * Departments
* * * * Employees
* Periods. To avoid add documents out of dates
* Stakeholder (Customer/Supplier). Including Payment Forms, Payment Methods
* * Addresses Commercial, Delivery, Invoicing, Collecting
* * Contact details
* * Bank Details
* Document Types. Tickets, (Purchase and sales Quote, Purchase and sales Order, Delivery, Entry, Sales Invoice, Purchase Invoice, Purchase and sales Return - equivalent to order) and sales and purchase credit note. Including Ammount, partner details... and its corresponding numbering seqences
* Document (Purchase and sales Quote, Purchase and sales Order, Delivery, Entry, Sales Invoice, Purchase Invoice, Purchase and sales Return - equivalent to order) and sales and purchase credit note. Including Ammount, partner details...
* * Line. SKU, Qty, Price, Discount, Tax
* * * LineDetail. Batch No, Serial No, Warehouse for Picking
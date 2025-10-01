# odoo-pos-absolute-discount
This Odoo module extends the Point of Sale (POS) functionality to provide custom discount features, allowing cashiers to apply absolute discount amounts to order lines instead of just percentage-based discounts.

**Features**
Absolute Discount Amounts: Apply fixed currency amount discounts to POS order lines
Free Product Handling: Automatically handles cases where the discount equals or exceeds the product price
POS Interface Integration: Adds a dollar button in the POS control panel for easy discount application
Visual Discount Display: Shows applied discount amounts on order lines in the POS interface
Backend Compatibility: Properly stores and processes discount amounts in the database

**Installation**
Install the module in your Odoo instance
Restart the Odoo server
Update the module list and install "Custom POS Discount"

**Usage**
Applying Discounts in POS
Open the Point of Sale and start a new order
Add products to the order as usual
Select an order line you want to discount
Click the dollar ($) button in the control buttons panel
Enter the discount amount in the currency input field
Press Enter to apply the discount

**Special Cases**
Free Products: If the discount amount equals or exceeds the line total, the product becomes free
Partial Discounts: For partial discounts, the system adjusts the unit price accordingly

**Technical Details**
**Models Extended**
pos.order.line: Added discount_amount field to store absolute discount values

**POS Frontend Components**
Control Button: Added dollar button for discount input
Order Line Display: Enhanced to show discount amounts

**Price Calculation:**
Modified to handle absolute discount amounts

Key Methods
set_discount_amount(): Sets absolute discount on order lines
getDisplayData(): Enhanced to display discount amounts and "FREE" labels
_load_pos_data_fields(): Includes discount_amount in POS data loading
_order_line_fields(): Processes discount_amount during order line creation

**File Structure**
custom_pos_discount/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── models.py
├── controllers/
│   ├── __init__.py
│   └── controllers.py
├── static/
│   └── src/
│       ├── js/
│       │   └── discount.js
│       └── xml/
│           ├── discount_button.xml
│           └── orderline_ui.xml
├── views/
│   ├── templates.xml
│   └── views.xml
├── demo/
│   └── demo.xml
└── security/
    └── ir.model.access.csv
    
**Dependencies**
Odoo Base
Point of Sale

**Compatibility**
Odoo 16.0+ (with POS frontend architecture)
Tested with the standard Odoo POS interface

**License**
This module is licensed under LGPL-3.

**Support**
For issues, questions, or contributions, please contact the development team.

**Notes**
This module complements existing percentage-based discount functionality
Discount amounts are stored in the currency of the POS session
The module maintains data integrity with proper field definitions and processing methods

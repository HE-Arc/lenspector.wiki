This section show how the application should look and gives precision on how user interface is supposed to be.

# Login page

When you connect to the application for the first time, you will be asked to authenticate yourself through the following login form:

[[https://github.com/HE-Arc/lenspector/blob/master/doc/ui-mockup/login.png|alt=login page]]

# Homepage

After being authenticated successfully, you can do some actions using the top navigation bar menu. Actions are grouped by domains. In this example you can see three different entries which are `Inventory`, `Orders` and `Customers`.

[[https://github.com/HE-Arc/lenspector/blob/master/doc/ui-mockup/inventory-menu.png|alt=homepage]]

You can see that multiple actions are available in the `Inventory` menu entry. You can check how many products you have in the internal stock by choosing the `On Hands Inventory` menu entry. There are actually three different inventories:

* On Hands Inventory: Products being in your company warehouse
* Remote Inventory: Products being at customers' and having not being payed yet. These products are paid when they are consumed by the customer.
* Sales: Product directly shipped and paid.


# Inventory list pages

Each of the inventories has its own page showing products in two ways:

* General View: Products are grouped by type and diopter in a table havin colums `Product Name`, `Diopter` and `Quantity`.
* Specific View: Products having common type and diopter are shown in a table having colums `Serial Number`, `Diopter` and `Expiration Date`

[[https://github.com/HE-Arc/lenspector/blob/master/doc/ui-mockup/inventory-list.png|alt=inventory page]]

# Updating products status

Each product unit can be moved from an inventory to another using a form looking like the following:

[[https://github.com/HE-Arc/lenspector/blob/master/doc/ui-mockup/product-update.png|alt=product status update page]]

You just have to specify the product's serial number and choose the inventory in which you want to put the product. Serial number can be either typed by hand or using a QR bar code reader.
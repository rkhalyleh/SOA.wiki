# Inventory Management system (IMS)

1. Abstract
	The inventory management system is structured as a service oriented system, it is exposed as web services, each subsystem of the IMS is structured and exposed as a standalone service that can be consumed by any client or other service independently, the services are controlled by an orchestration service controlling the workflow and logic, the orchestration of the services is responsible of managing the web services composition.
The services are exposed as RESTFul services, represented in JSON data, the architectural details below specifies the system high level and overall structure and the communication of services.  

2. IMS Description
The system is responsible for managing full inventory system, it is exposed to the user as web and mobile system, IMS is structured as subsystem, each of which is responsible for managing and controlling part of the system, such that the user might consume one or more service for executing one functionality, independent operations are executed in parallel, whereas dependent services are executed sequentially, orchestration service is composing other services according to the predefined workflows achieving the desired logic.
IMS is expected to manage the warehouse, orders, customers, suppliers, shipment, mail, GPS, mail system, and catalog system. The services will expose its data independently and orchestrated in workflows.
The subsystems are:
   1. Payment subsystem, it includes invoices, payment methods, calculating order payment quantity, and defining payment validity.
   2. Warehouse subsystem, this subsystem is responsible of managing and tracking warehouse items, as well as exposing the items for the authenticated client
   3. Shipment subsystem which is responsible about shipping the package to the customer.
   4. GPS subsystem, which is responsible for tracking the shipped packages.
   5. Mail subsystem, which is used to communicate with customers and departments.
   6. Ordering subsystem, which is used to manage orders.
   7. Personnel subsystem, which is responsible for managing the personnel who is executing the tasks assigned.
   8. Authentication subsystem which has a responsibility to authenticate operation.
   9. Customers’ subsystem, this system holds information about customers of the system.
  10. Product Catalog subsystem, this system holds detailed information about items, products, categories, history of items, suppliers as detailed below:
     A. Configure product types and classify them into subtypes such as assets, components, and consumables.
     B. Categorize all products.
     C. Create a record of all products in environment with necessary details such as price, tax rates, warranty, and depreciation rates.
     D. Associate every product with a vendor and a maintenance vendor for easy tracking.
![](https://drive.google.com/open?id=0B_f3DaKjtiXTZGE5TEhycE43ajQ)
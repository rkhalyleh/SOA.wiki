# Inventory Management system (IMS)

1. Abstract
	The inventory management system is structured as a service oriented system, it is exposed as web services, each subsystem of the IMS is structured and exposed as a standalone service that can be consumed by any client or other service independently, the services are controlled by an orchestration service controlling the workflow and logic, the orchestration of the services is responsible of managing the web services composition.
The services are exposed as RESTFul services, represented in JSON data, the architectural details below specifies the system high level and overall structure and the communication of services.  

2. IMS Description
The system is responsible for managing full inventory system, it is exposed to the user as web and mobile system, IMS is structured as subsystem, each of which is responsible for managing and controlling part of the system, such that the user might consume one or more service for executing one functionality, independent operations are executed in parallel, whereas dependent services are executed sequentially, orchestration service is composing other services according to the predefined workflows achieving the desired logic.

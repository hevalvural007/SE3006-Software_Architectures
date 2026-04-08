# LAB 01 Report

## Layered Architecture Implementation

In this laboratory assignment, a basic order and product management system was developed in accordance with N-Tier architecture principles using the Java. The main objective of the project is to separate different responsibilities into logical layers (packages) to increase the maintainability, flexibility, and readability of the code.

### System Architecture and Layers

The project is divided into four main packages based on the Separation of Concerns principle:

* **Domain Layer:** Represents the core business objects and data structures of the system.
    * `Product.java`: The class defining the product attributes (data model).
    * `Order.java`: The class holding the order information.
* **Persistence Layer:** Responsible for data access, reading, and saving operations.
    * `ProductRepository.java`: The repository class providing access to product data and abstracting database operations.
* **Business Layer:** The layer where the core business logic of the system is implemented.
    * `OrderService.java`: The service class managing the core logic related to order operations and communicating with the Persistence layer for data operations.
* **Presentation Layer:** The layer that receives and processes requests from the outside world (or the user).
    * `OrderController.java`: The controller class handling incoming requests and calling the services in the Business layer to perform the relevant operations.
* **Entry Point:**
    * `Main.java`: The main class where the application is launched. The creation of the relevant objects (repository, service, controller) and their injection into each other (the basic logic of dependency injection) are handled here when the system runs.

### Conclusion and Evaluation
The given assignment has been successfully completed, and the data flow within the system has been established unidirectionally as `Presentation -> Business -> Persistence`. Dependencies between classes have been minimized through proper layering, resulting in a more manageable code structure.

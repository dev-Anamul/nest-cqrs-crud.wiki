## Let's Know the workflow:
Here we use **CQRS** (Command, Query, Responsibility and segregation) design pattern in our ERP REST API. Understanding CQRS let's build a simple CRUD application and see the complete workflow how our application work.

All routes are divide into two parts **Command** and **Query**.Any routes that change database state we execute **command** on the other hand for reading database state we execute **Query**.

## Create:
For Creating new entry at first go to the controller and make an endpoints using POST method. As per we know, for updating database state controller execute a command. Following example, controller execute **CreateUserCommand**.

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/48f13f0c-1f48-41c4-88a6-1f290f3b2101)

Every command that dispatch from our controller handle by a specific command handler. In our example, **CreateUserCommand** command handle by the **CreateUserHandler** which called aggregate service for dispatching an event. Here is our **CreateUserHandler**

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/73142425-c53d-42fb-820b-db720fae2167)

Aggregate service finally dispatch an event and our application react with this event. In our Example for creating a new user, Aggregate Service dispatch **UserCreatedEvent**. Here is the example code..

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/d7594147-1269-4f1f-bd8f-994b922ba76c)

As like command, Every event handled by a specific event handler which call the service for creating new entry. In Our example, **UserCreatedEvent** event handle by **UserCreatedHandler**. Here is the event handler code..

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/ae2f0d86-3e09-42e5-8540-51e3fa135799)

Finally, service call the repository and create a new entry to the database. In our example, user service call the repository and create a user to the database. 

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/776f4a93-5425-469d-9b05-0b4ffc3bb77d)

## Read:
For reading data from database, at first we go to the controller and create an endpoints using GET method. As per we know, for reading or retrieving data from database need to execute QUERY from controller. In our example for reading users data execute **ListUsersQuery**

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/03a57e2a-daf4-4fbd-b968-1c5c93e64fdc)

As like command, every Query handled by a specific Query handler. Query call the aggregate service for reading data. In our example ListUsersQuery handled by the **ListUsersHandler** handler. Here is the example code of **ListUsersHandler**

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/ac8870ab-bcc7-4336-8282-97523ba37631)

Query handler call the aggregate service and then aggregate service directly call the service. In our example ListUserHandler call the userAggregate service and user Aggregate service call the user service..

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/cd9364ff-24cf-45ca-9b3e-119271418ad6)

Finally, User service call the repository and retrieve the data..

![image](https://github.com/dev-Anamul/nest-cqrs-crud/assets/89156914/73d7dc65-294c-449d-a622-45908d4e54ac)

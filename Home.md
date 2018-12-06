Welcome to the deliveryapp wiki!

This is a restaurant delivery management system with a two types of users: store owner and delivery persons
The store owner can create/cancel a task, track the current and past status of the task.
The delivery person can accept a task, and mark it accepted, completed or declined.

### App workflow:
1. Store owner creates a task with one of three priorities - High , Medium, Low.
2. The task gets queued in a rabbitmq queue.
3. A task, that is the rabbitmq priority queue, picks up the latest task which is prioritized by rabbitmq and assigns it to a delivery person at random. The only condition to check is that the delivery person can't have more than 3 accepted tasks.
4. The assigned delivery person gets a real time update, and now needs to Accept a task or decline it.
5. If the task is accepted, then delivery person can go ahead and either complete the task or decline it.
6. If task is declined, the task gets requeued for some other person to pick.
7. The store owner also gets real time updates on the current state of the task.
8. The store manager can see all the state transitions on going to the task's details page.

### Technical aspects
1. The dashboard needs to be loaded just once, the app will update the UI through websockets.
2. RabbitMQ consumer is created as a management command so it can be run as a separate process.
3. Channels-1.1.5 runs for Python 2.7, but throws an error. To resolve it, in the site-packages, find channel-1.1.5, and rename the types.py file to something like typer.py.

### Setup
1. Install dependencies using `pip install -r requirements.txt`
2. Make sure you have a RabbitMQ server running.
3. Run the migrations, create users of types - _store_manager_ and _delivery_person_
4. In a separate terminal window, run `./manage.py rabbitmq_consumer` to run the RabbitMQ consumer as a separate process (can be converted to a supervisor task)
5. Run the server and notice the server runs with websockets enabled.

### Screenshots
1. Task create:
![Task Create](https://user-images.githubusercontent.com/5203279/49607947-6bf2a780-f9bd-11e8-90b3-48f4de6f58a9.png)
2. Store Manager Screen:
![store manager dashboard](https://user-images.githubusercontent.com/5203279/49607911-554c5080-f9bd-11e8-95e7-a773f82ee572.png)
3. Delivery Person dashboard - new task
![new task](https://user-images.githubusercontent.com/5203279/49607980-7e6ce100-f9bd-11e8-81b6-eeaef791129d.png)
4. Delivery person dashboard - accepted task
![accept task](https://user-images.githubusercontent.com/5203279/49608032-a3f9ea80-f9bd-11e8-88d7-7f124fef407a.png)
5. Store manager notified
![notification](https://user-images.githubusercontent.com/5203279/49608689-4f576f00-f9bf-11e8-9acd-136aaacdc605.png)
6. Store Manager - Task state transitions
![state transitions](https://user-images.githubusercontent.com/5203279/49608790-95acce00-f9bf-11e8-8081-6bffff0e16e2.png)
Welcome to the deliveryapp wiki!

This is a restaurant delivery management system with a two types of users: store owner and delivery persons
The store owner can create/cancel a task, track the current and past status of the task.
The delivery person can accept a task, and mark it accepted, completed or declined.

App workflow:
1. Store owner creates a task with one of three priorities - High , Medium, Low.
2. The task gets queued in a rabbitmq queue.
3. A task, that is the rabbitmq priority queue, picks up the latest task which is prioritized by rabbitmq and assigns it to a delivery person at random. The only condition to check is that the delivery person can't have more than 3 accepted tasks.
4. The assigned delivery person gets a real time update, and now needs to Accept a task or decline it.
5. If the task is accepted, then delivery person can go ahead and either complete the task or decline it.
6. If task is declined, the task gets requeued for some other person to pick.
7. The store owner also gets real time updates on the current state of the task.
8. The store manager can see all the state transitions on going to the task's details page.


Screenshots

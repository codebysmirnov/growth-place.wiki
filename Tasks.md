![tasks-growth-place-1 0 0](https://user-images.githubusercontent.com/34867277/160246615-ca7a0ab8-f74d-4d2b-be7c-bde2f54bf3ec.png)

# About 

The task is the main component of the growth place application. The task helps the user to fix their goals and build a way to achieve them.
Task is difficult entity, with different features and relations.

Relationships of tasks can be very different:
- can be assigned to a user
- can be assigned to a team
- may have a subtask
- may be related to another task
- may be related to the project

All this suggests the idea that need to look towards the graph database.
A dgraph is considered as the main option. Why? Because its free, has many stars, non cloud, has sharding and can makes consistent relations.

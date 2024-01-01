This is the landing page for AWS and how its used within the Project Bilal Cloud system

# Lambda

We will use lambda functions to run all of our cloud operations. 

> [!IMPORTANT]
> It is important to that we stay within the free tier for these operations.  
> 
> 1 Million Requests per month
>
> 3.2 Million Seconds of compute times

## Scheduler
At 1AM UTC, grab all of our DB user information, and calculate prayer times for that day, and upsert the new information. 

## Caller
Every minute query the database for any timestamps that match the current time. 

If a prayer time matches for a user, add message to MQTT channel for that device.  Device will receive the mqtt message and process the action accordingly. 

## Serverless API Commands
Have a set of functions that accept requests from the Bilal Companion app. A complete list of these endpoints can be found at [Project Bilal Stoplight](https://project-bilal.stoplight.io/).
# Bot Flow Diagram
![Bot Architecture Diagram](https://github.com/dlrocker/pikamon-py/blob/main/ArchitectureImages/BotArchitectureFlow.jpg)

# Bot Architecture
The above diagram indicates the goal for the ending architecture for the bot. Overall, the architecture is very simple. There are 3 components:
1. Discord Server, which contains users
2. Raspberry Pi Server on which the Bot service will run
3. A Docker container with our Bot

### Discord Server
The Discord server can be any valid server on Discord. Instructions for how to setup the bot to run on the Discord server can be found on this projects [README](https://github.com/dlrocker/pikamon-py). Since this is a Discord bot it makes sense to show its position in the overall architecture. However, it is important to note that you do not host Discord servers - that is something taken care of by Discord.

### Raspberry Pi Server
The next part of the architecture, the Raspberry Pi server, requires a bit more explanation. It is important to note that we want our bot to always be running. However, this is not an enterprise bot. This means we can sustain downtime in the bots service (we don't need high availability with the bot running on multiple cloud servers). Consequently, a simple runtime environment that is running most of the time is sufficient. That is where Raspberry Pi comes in. It is essentially a mini server/computer. It has a CPU, RAM, SSD as a hard drive, and supports internet through an ethernet connection. You can even use it with a monitor. It requires much less space than a normal laptop or desktop, and it will only draw a fraction of the power. Thus, it is a cheap way to have your bot always up and running (especially if, like me, you turn your desktop computer off at night).

### Docker Container
Finally, the runtime environment. Even though we use Raspberry Pi, we still need a way to _run the bot_. In order to make the bot platform agnostic we can build the bot into a Docker container and simply run Docker on the Raspberry Pi. The benefit of using Docker is:
- Later you can decide to host it on another platform, such as a Cloud provider
- We can control our runtime, without worrying about the underlying OS
- We can run more than one bot at a time without conflicts
- If necessary, then you can leverage other tools around Docker to control applications on Raspberry Pi

I want to expand briefly on the last point. It is possible to run Minikube on Raspberry Pi (details won't be discussed here). Thus, if you wanted to:
- Coordinate multiple bots
- Share a database as a service
- Share configuration or secrets
- Have common services
- etc...

Then this is something you could explore. There is a healthy ecosystem around Kubernetes (and therefore Minikube), so this could be a way to work on eventually transitioning your Bot to the cloud.


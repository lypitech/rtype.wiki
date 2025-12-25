Here's everything you might need to contribute to the client binary of the rtype.

# Tree
First of all, you need to know about the current tree, so:
```bash
src
├── app.cpp
├── app.hpp
├── handlers
│   ├── handle_spawn.cpp
│   ├── handle_update_position.cpp
│   ├── handle_world_init.cpp
│   └── handlers.hpp
├── main.cpp
└── systems
    ├── network.cpp
    └── network.hpp
```

# Rules
In the **system** directory, you will put all the systems to register into the `ecs`.

In the **handlers** directory, you will put all the packet handler functions. Mind to also put them in the `handlers.hpp` file to include them all.

All the **network** interactions (such as sending packets) are to be done by the `MainThread` (referred as such in the logs).

All the **packet callback** functions need to be registered to the client in the `registerAllCallbacks()` method of the client `app`.

>[!NOTE]
> **Tip** If you need to know who is executing a piece of code try logging `LOG_TRACE_R2("Here")`. The threads are labelled so you can identify it in the logs.

When creating a packet handler, you must push the function into the `_actionQueue` for it to be executed by the `MainThread`.

**TLDR:**
```mermaid
sequenceDiagram
    participant IO as IO Thread
    participant Q as ActionQueue
    participant Main as Main Thread

    Note over IO: Receives Packet
    IO->>Q: Push Lambda (Capture Packet)
    Note over Main: Game Loop
    Main->>Q: Pop Action
    Main->>Main: Execute Handler (Safe ECS Access)
```
___
# Usage

## Running the client
The client runs itself on creation. then runs the `io_context` in another thread.
Here's how to connect to `127.0.0.1:4242`:
```cpp
client::App client("127.0.0.1", 4242);
```

And here's how to run this actual game:
```cpp
client.run();
```

Without this call, the game won't be executing packet handlers and will not run any of the system.

---
## Pushing an action

When trying to execute actions (such as `packet::handlers`), you need them to be executed in the same thread as the `ecs` to avoid `race conditions`.

To do so, there is a `ConcurrentQueue<Callback>` to push the functions to be executed. Don't worry the queue is thread safe.
Here's the type `Callback`:
```cpp
using Callback = std::function<void(HandlerToolbox&)>;
```

```cpp

const auto yourFunction = [](HandlerToolbox& tb) { LOG_INFO("We are here."); };

_actions.push(yourFunction);
```

## Register a packet handler

When creating packet handlers, we need to pass the packet to the function, but the `Callback` type won't let us do that.
So push the function as follow:
```cpp
_client.getPacketDispatcher().bind<packet::Spawn>(
    [this] // 1. IO THREAD CONTEXT
    (const SessionPtr& session, const packet::Spawn& packet) 
    {
        // We are currently in the Network Thread. 
        // We CANNOT touch the ECS here.
        // We must push a task to the Main Thread.

        _actions.push(
            [packet] // 2. Capture packet BY VALUE (Copy)
            (HandlerToolbox& tb) 
            {
                // 3. MAIN THREAD CONTEXT
                // This runs later, safely inside the Game Loop.
                packet::handler::handleSpawn(packet, tb); 
            }
        );
    });
```

The action are then popped in the `MainThread` and executed given the toolbox.

---
## Adding a new system

To develop the `gameLoop`, you will need to use systems, you will develop them in a `.cpp` and a `.hpp` files as follow:
```cpp
#pragma once

namespace systems {

class Renderer final : ASystem
{
public:
	Renderer(const std::unique_ptr<rtecs::ECS>& ecs);
	
	void apply(rtecs::ECS& ecs) override;

private:
	asset::Manager _assetManager;
}

}   // namespace systems
```

>[!WARNING]
> **Namespace Naming** Use the namespace `systems` (plural). Do not use `system` (singular), as it conflicts with the standard C++ function `std::system` defined in `<cstdlib>`

>[!IMPORTANT]
> You absolutely need the `ecs` to create the `Bitset` because id depends on the register order.

```cpp
#include "Renderer.hpp"

namespace systems {

Renderer::Renderer(const std::unique_ptr<rtecs::ECS>& ecs)
: ASystem(ecs->getComponentsBitSet</* Put here the needed components for the system to work. */>())
{
// Do anything here if needed.
}

void Renderer::apply(rtecs::ECS& ecs)
{
// Implement here.
}

}   // namespace systems
```

>[!NOTE]
> Even if the systems are inheriting from an abstract, they can have private methods and members.
> They can have custom constructors too.

Then to register the systems, go in the `app.cpp` file in the `registerAllSystems` method.
```cpp  
_toolbox.engine.getEcs()->registerSystem(  
	std::make_unique<systems::Renderer>(_toolbox.engine.getEcs()));  
```

---
## Add a component
If you need to add a component only used by the client, create a `components` directory inside `src` then create the component itself:
```
namespace components {

struct Sprite { // No need to have a texture, the assetManager loads them
	Color color;
	int type;
	float scale;
};

}   // namespace components
```

Then, since the texture is not part of the type `GameComponents`, we need to register it ourself, go to `registerAllComponents()`:
```cpp
// app.cpp

_toolbox.engine.getEcs()->registerComponent<components::Sprite>();

```
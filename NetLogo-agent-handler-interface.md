This file is a small interface that is used to do I/O between a NetLogo model and the framework itself. It is placed within the folder /multiagent-models/netlogo/agent_handler.py and the has the following functions:

```python
def request_to_register(model, min, max):
    """
        Sends a message to the register to create
        agents based on the what comes from NetLogo.

        Currently this runs when a container containing a netlogo
        model goes up.

        Args:
            model: the name of the model that is sending the message
            min: the minimum amount of agents
            max: the maximum amount of agents
    """

    data = json.dumps({
        "type_id": Model_Type.NETLOGO.value,
        "model": model,
        "min": min,
        "max": max
    })

    channel.basic_publish(
        exchange='',
        routing_key='register',
        body=data
    )

    connection.close()

    return True
```

Can be instantiated in your model via *setup-agent-handler* 

```netlogo
to setup-agent-handler
  py:setup py:python3
  py:run "import sys"
  py:run "sys.path.append('/multiagent_models/netlogo')"
  py:run "from agent_handler import request_to_register"
end
```
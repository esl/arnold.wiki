# Common Structure
Arnold has 7 components. Most of them have one main module or API for interaction with other modules and an agent for internal logic. The agents are typically not used in other modules for easier code reading. 

## Example (Sensor module):
* **Supervisor**: Starts the sensors for the metrics
* **Sensor**: API for a sensor can be called from other modules
* **Agent**: Stores the sensor cache, only used inside the `Arnold.Sensor` namespace.

## Useful phrases
* **NodeID**: Name of the node (or application) where the metrics are coming from
* **SensorID**: Metric name
* **SensorUUID**: UUID combination made with `Arnold.Utilities.id/2` from the `NodeID` and `SensorID`. The `id` field for a sensor.
* **Sensor**: Processing incoming metric values for one metric. Contains the `hourly`, `daily`, and `weekly` incoming metrics alongside the predictions.
* **Dataset**: Struct that is sent to the neural network model (Axon model) during the training process.
* **Simple prediction**: Predictions made with [Exponential Smoothing algorithms](https://otexts.com/fpp3/expsmooth.html)
* **Complex prediction**: Predictions made with the Axon model state
* **Tag**: Time tag, that defines the window for the training data, the number of values needed to calculate an upper-tier metric. From the hourly metrics, the daily gets calculated as the average of the past window. Check the [docs](https://esl.github.io/arnold/Arnold.Sensor.html#t:tag/0) for more information.

## Files
```
lib
├── application.ex
├── arnold.ex
├── manager.ex
├── supervisor.ex
├── database
│   ├── database.ex
│   └── tables
│       ├── manager.ex
│       ├── network_model.ex
│       └── sensor.ex
├── load_balancer
│   ├── agent.ex
│   ├── load_balance.ex
│   └── supervisor.ex
├── neural_network
│   ├── data_set.ex
│   ├── models.ex
│   ├── neural_network.ex
│   └── preprocess.ex
├── plug
│   ├── errors.ex
│   ├── router.ex
│   ├── verify_get_request.ex
│   └── verify_post_request.ex
├── sensor
│   ├── agent.ex
│   ├── sensor.ex
│   └── supervisor.ex
├── statistics
│   ├── basic.ex
│   ├── correlation.ex
│   ├── decomposition.ex
│   ├── exponential_smoothing.ex
│   ├── mann_kendall.ex
│   └── math.ex
└── utilities
    ├── benchmark.ex
    ├── config.ex
    └── utils.ex
```
# Application

## Arnold
Contains the main functions for communication with other nodes or applications.
* `Arnold.feed/4` writing data to sensors
* `Arnold.predict/3` Gets a prediction
* `Arnold.predict/2` Gets a prediction. Uses the UUID of the `node_id` and `metric_name` or as called in Arnold `sensor_id`
* `Arnold.analyse/4` Gets the analysis information for a specific sensor.

## Application
Fetches the port number for the rest API and sets up the mnesia database with the help of [Memento](https://github.com/sheharyarn/memento).
Also starts the supervisors and the manager.

## Manager
Responsible for sending incoming data to the correct sensor [agent](https://hexdocs.pm/elixir/1.13.4/Agent.html), saving sensors every 5 second and marks metrics for training if they have reached their thresholds defined by the time tag.

# Database
# Load Balancer
# Neural Network
# Plug (RestAPI)
# Sensor
# Statistics
# Utilities
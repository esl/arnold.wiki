# Common Structure
Arnold has 7 components. Most of them have one main module or API for interaction with other modules and an agent for internal logic. The agents are typically not used in other modules for easier code reading. 

## Example (Sensor module):
* **Supervisor**: Starts the sensors for the metrics
* **Sensor**: API for a sensor can be called from other modules
* **Agent**: Stores the sensor cache, only used inside the `Arnold.Sensor` namespace.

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
# Database
# Load Balancer
# Neural Network
# Plug (RestAPI)
# Sensor
# Statistics
# Utilities
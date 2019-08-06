The federated node has a system test which spins up two interchange nodes with docker compose.

Because of difficulties generating the server keys before running the systemtest, the key generation is moved to a different docker compose file: /systemtest-keys.yml.

In order to generate the keys necessary to run the system test: 

`docker-compose -f systemtest-keys.yml up --build`

Use the docker compose file to run the system test: 

`docker-compose -f systemtest.yml up --build`

The docker compose file used for the system test is /systemtest.yml. 

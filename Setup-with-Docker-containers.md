## Setup with Docker containers
- [With docker compose](#with-docker-compose)
- [With ready-to-use shell scripts](#running-premade-shell-scripts)
- [From the source code](#running-from-source-code)

### Prerequisites

This project was fully developed and runs online using Docker containers. To test it on your local machine, make sure to have [Docker installed](https://docs.docker.com/get-docker/).

>Note: for this project, the **SQLServer** container runs on port *1401* and the **API** container on port *5000*. Make sure both ports are not being used before creating the containers.


### With docker compose

1. on terminal, go to project root folder, where the file **`docker-compose.yaml`** is
3. enter the command 
```sh
 docker compose up
 ```
4. wait for the containers to finish loading
5. go to http://localhost:5000/swagger/index.html, should work

### Running ready-to-use shell scripts

To make easier to run the project, there are some premade shell scripts that pull and runs the containers
1. from the root folder, enter the folder './setup'
2. run the files:
	- `1-docker-network.sh`
	- `2-docker-sqlserver.sh`
	- `3-docker-store-api.sh`
3. wait for the containers to finish loading
4. go to http://localhost:5000/swagger/index.html, should work  


### Running from source code

1. run the SQLServer container using **one of the following methods**:
	- from premade shell scripts:
		- from the root folder, enter folder `'./setup'`
		- execute the file **`2-docker-sqlserver.sh`**						
	-  from terminal command line:
		1. On the terminal, enter the command: 
		```sh
		docker run -d -p 1401:1433 --name sqlserver -e ACCEPT_EULA=Y -e SA_PASSWORD=1q2w3e4r@#$ mcr.microsoft.com/mssql/server:latest
		```
2. run the cloned project 
3. go to http://localhost:5000/swagger, should work
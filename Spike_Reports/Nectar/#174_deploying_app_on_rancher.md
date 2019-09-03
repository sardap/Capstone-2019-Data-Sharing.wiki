### Spike Number: 174
### Spike Title: deploying app on rancher

Paul Sarda
26/08/2019

### Goals / Deliverables
- How to deploy a docker container on rancher


### Technologies, Tools and Resources Used
- Rancher
- Docker

#### Prerequisites:  
- github account registered with rancher

#### Setup and deploying hello world
1. Go to the website listed [here](https://docs.google.com/spreadsheets/d/18nMcDOh0yZUtZSQBoUVyPMPDzvXjxU1w7wDMxA8bZdM/edit?usp=sharing) under rancher
    - Select Log In with Github and log in
2. Select the target cluster from Broker or Const (Blockchain Consortium) ![](https://i.imgur.com/i2xlagX.png)
    - Each cluster has it's own docker containers own networking and own nodes
3. Select a project The project is a sub scope under the cluster. ![](https://i.imgur.com/qrb2tzw.png)
    - I Have been putting everything into the **default project** because it's all under the same scope so far.
4. The next screen are the workloads, these are each of the docker containers which are running on the clusters project ![](https://i.imgur.com/pJD1QnC.png)
    - There is also a sub scope here called namespace this is useful for grouping together workloads.
5. Click on Deploy ![](https://i.imgur.com/Zw1Qky5.png)
6. This is the deploy screen where you specify the docker container
    - Name: Name of the container
    - Workload Type: I haven't read much into this but I just use scable deployment
    - Docker Image: Name of the docker image to use this should be on docker hub under our [repo](https://cloud.docker.com/u/capstonegroup30/repository/list). If you are not part of this please message paul your docker hub id.
    - Port Mapping: ![](https://i.imgur.com/WA6tCNA.png) you can publish a docker port like your would normally with -p. 
        - NodePort will just assign a random Port for the workload which is shared between all the containers.  
        - Cluster IP: Allows the workload to only be accessed within the cluster. 
        - The others: TBD.
        - **NOTE:** If you cannot access the port first ssh into the node it is running on and try to access it from their, If it works then you need to open the nectar port. How to do that can be found [here](https://github.com/sardap/Capstone-2019-Data-Sharing/wiki/%23180_Opening_port_nectar)
    - Volumes: These are too wacky for the scope of the spike report.  
    - The other options are very self explanatory.
7. Press Launch
8. Now you can see your new workload on the workloads screen ![](https://i.imgur.com/QWYLW31.png)
9. You can click on the workloads name to view the state of the running containers ![](https://i.imgur.com/ZjROg5D.png).
    - Note the endpoints with the randomly assigned port and IP this will not change no matter which node the container is running. 
10. Finally you can click edit to change some options after creating the workload this will destroy the running containers and redeploy the containers with the new options.  

#### Expanding this.
If the volumes section needs to be expanded just message Paul and I will add it.
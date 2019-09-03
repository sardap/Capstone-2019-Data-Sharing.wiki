### Spike Title: deploying app on rancher

Paul Sarda
03/09/2019

### Goals / Deliverables
- How to Open a port on nectar

### Technologies, Tools and Resources Used
- Nectar

#### Prerequisites:  
- A nectar project

#### Opening a port
1. Select the networking tab on the main nectar page ![](https://i.imgur.com/mLjEEo3.png)
2. Select the security groups tab ![](https://i.imgur.com/JMoxAJm.png)
3. Select an existing security group or make a new one ![](https://i.imgur.com/nJfoVBB.png)
4. If create new one was selected fill in the name of the new group ![](https://i.imgur.com/xtTGcCv.png)
5. here you can see the two default rules and a add rule button click on that ![](https://i.imgur.com/qqZ4SjQ.png)
6. Here you can see the add rule page all these terms are standard and you can look them all up to understand them click on add rule after your done ![](https://i.imgur.com/r8mHtME.png).
7. Keep adding rules until your happy and go back to the instances page 
8. select the array and click on edit instance drop down ![](https://i.imgur.com/UOwB0Tb.png)
9. Click on the security groups tab and You should see your new group on the left press the plus next to it and now it will be applied to your instance ![](https://i.imgur.com/SuuWdrX.png)
10. press save and all done those ports should be open now.

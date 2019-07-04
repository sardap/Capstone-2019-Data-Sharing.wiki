### Spike Number: 139
### Spike Title: Nectar CLI and public IP instance

Andrew Davis
4/7/19

### Goals / Deliverables
- How to install the Openstack CLI tools
- How to create an instance using the tools with a public IP


### Technologies, Tools and Resources Used
- Bash
- Openstack CLI


### Tasks Undertaken

#### Prerequisites:  
- Windows users: The process requires setting environment variables from a script.  This is not something a Windows command prompt can do.  You can statically set them via Windows but I suggest using Git Bash (msys) or WSL (windows subsystem for Linux).  WSL is probably the easier choice.
- The Openstack (Nectar) CLI tools require Python.  

#### Setup and Hello world
1. Install the command line tools
    - Using Linux/Windows Subsystem for Linux on Ubuntu 18.04
    `$sudo apt install python-openstackclient`
    - Using Python package manager (PIP) directly:  
    `$pip install python-openstackclient`  
    NOTE: This worked for Paul, but not for Andrew.  Carefully read the last line of output, Andrew's case PIP segfaulted.

2. Get the Openstack RC file.  In the Nectar dashboard click API access from the sidebar.  Then click the Download Openstack RC file. This will download a small bash script.  

3. Generate a Nectar password (note this is separate from your Swinburne password).  
   1. Click on your email address in the top right corner and click settings from the drop down.  
   2. Click reset password on the sidebar
   3. Click the reset password button.  
   4. A popup will appear with a randomly generated password.  Copy that password into a text file somewhere safe.  

4. `source` the RC file to load up the environment variables
   1. cd to the directory where the Openstack RC file was downloaded to
   2. Run `$source Privacyblockchain-openrc.sh` You'll be prompted to enter a password.  Enter the password generated in step 3.  
   NOTE: This step will have to be done every again before you use the CLI tools if you've closed your terminal.  

5. Hello-world the tools to test everything works.  
   - Don't just copy paste this command, it requires you also select your ssh key based on the name you gave it when you set it up via the Nectar dashboard.  
   - Give it a unique name as it will error out if you try to create an instance with a name already in use.  
    `$openstack server create --flavor m1.small --image afccf48a-9426-4618-86dc-0ceb636f0169 --nic net-id=5033cd0e-e4c7-4ff6-ae11-b384fa8613e0 --key-name YOUR_KEY_NAME_HERE --security-group default YOUR_INSTANCE_NAME_HERE`
    If it was successful you should get output similar to this:  
`+-----------------------------+-------------------------------------------------------------------------------+`
`| Field                       | Value                                                                         |`
`+-----------------------------+-------------------------------------------------------------------------------+`
`| OS-DCF:diskConfig           | MANUAL                                                                        |`
`| OS-EXT-AZ:availability_zone |                                                                               |`
`| OS-EXT-STS:power_state      | NOSTATE                                                                       |`
`| OS-EXT-STS:task_state       | scheduling                                                                    |`
`| OS-EXT-STS:vm_state         | building                                                                      |`
`| OS-SRV-USG:launched_at      | None                                                                          |`
`| OS-SRV-USG:terminated_at    | None                                                                          |`
`| accessIPv4                  |                                                                               |`
`| accessIPv6                  |                                                                               |`
`| addresses                   |                                                                               |`
`| adminPass                   | ue55ea5boF6V                                                                  |`
`| config_drive                |                                                                               |`
`| created                     | 2019-07-04T02:39:07Z                                                          |`
`| flavor                      | m1.small (0)                                                                  |`
`| hostId                      |                                                                               |`
`| id                          | 54e7108b-3f24-44d3-8f76-f1a4f3bd854d                                          |`
`| image                       | NeCTAR Ubuntu 18.04 LTS (Bionic) amd64 (afccf48a-9426-4618-86dc-0ceb636f0169) |`
`| key_name                    | Andrew                                                                        |`
`| name                        | Bionic_Test                                                                   |`
`| progress                    | 0                                                                             |`
`| project_id                  | 6f82b0ac2aa24e4289f83643f35ee286                                              |`
`| properties                  |                                                                               |`
`| security_groups             | name='d04afccf-6c3f-4cda-99e2-3c538ec4e09c'                                   |`
`| status                      | BUILD                                                                         |`
`| updated                     | 2019-07-04T02:39:08Z                                                          |`
`| user_id                     | 7342ae82d7f14df5aa4803e02a223b05                                              |`
`| volumes_attached            |                                                                               |`
`+-----------------------------+-------------------------------------------------------------------------------+`


6. Check the Nectar web interface to see if you instance has been created.  It should have created an Ubuntu 18.04 (based off the image ID) and create a public IP address.  Wait until the status says `active`

7. ssh into the box.  This might not work initially, I had to sometimes wait 2-3 mins before the ssh daemon was up and running.  By default the username setup to use your ssh key on an Ubuntu image is `ubuntu` so run `$ssh ubuntu@IP-ADDRESS-HERE`

8. Clean up your image if this was just a test.  We only have 12 instances max for the project.  

#### Making life easier re the password
Entering the long string password is annoying.  You can put the key directly into the Openstack rc file though in the real world this would be considered poor security practice.

To do so the openstack RC file looks like this (it will have your username instead of mine)
````
#!/usr/bin/env bash
# To use an OpenStack cloud you need to authenticate against the Identity
# service named keystone, which returns a **Token** and **Service Catalog**.
# The catalog contains the endpoints for all services the user/tenant has
# access to - such as Compute, Image Service, Identity, Object Storage, Block
# Storage, and Networking (code-named nova, glance, keystone, swift,
# cinder, and neutron).
#
# *NOTE*: Using the 3 *Identity API* does not necessarily mean any other
# OpenStack API is version 3. For example, your cloud provider may implement
# Image API v1.1, Block Storage API v2, and Compute API v2.0. OS_AUTH_URL is
# only for the Identity API served through keystone.
export OS_AUTH_URL=https://keystone.rc.nectar.org.au:5000/v3/
# With the addition of Keystone we have standardized on the term **project**
# as the entity that owns the resources.
export OS_PROJECT_ID=6f82b0ac2aa24e4289f83643f35ee286
export OS_PROJECT_NAME="Privacyblockchain"
export OS_USER_DOMAIN_NAME="Default"
if [ -z "$OS_USER_DOMAIN_NAME" ]; then unset OS_USER_DOMAIN_NAME; fi
export OS_PROJECT_DOMAIN_ID="default"
if [ -z "$OS_PROJECT_DOMAIN_ID" ]; then unset OS_PROJECT_DOMAIN_ID; fi
# unset v2.0 items in case set
unset OS_TENANT_ID
unset OS_TENANT_NAME
# In addition to the owning entity (tenant), OpenStack stores the entity
# performing the action as the **user**.
export OS_USERNAME="101301597@student.swin.edu.au"
# With Keystone you pass the keystone password.
echo "Please enter your OpenStack Password for project $OS_PROJECT_NAME as user $OS_USERNAME: "
read -sr OS_PASSWORD_INPUT
export OS_PASSWORD=$OS_PASSWORD_INPUT
# If your configuration has multiple regions, we set that information here.
# OS_REGION_NAME is optional and only valid in certain environments.
export OS_REGION_NAME="Melbourne"
# Don't leave a blank variable, unset it if it was empty
if [ -z "$OS_REGION_NAME" ]; then unset OS_REGION_NAME; fi
export OS_INTERFACE=public
export OS_IDENTITY_API_VERSION=3
````
To change the file.  Replace these three lines:
````
echo "Please enter your OpenStack Password for project $OS_PROJECT_NAME as user $OS_USERNAME: "
read -sr OS_PASSWORD_INPUT
export OS_PASSWORD=$OS_PASSWORD_INPUT
````
With
````
export OS_PASSWORD=YOUR_PASSWORD_HERE
````

Now when you `$source Privacyblockchain-openrc.sh` it will load the password into the environment variable automatically.


#### Instantiating different images
1. In the Nectar web interface select Compute then Images from the sidebar.  
2. Click on an image you want eg NeCTAR CentOS 7 x86_64
3. Copy the ID eg `156f4c28-d42d-45a7-8625-616ce5b91392`  
    - NOTE: the default user is also listed on this page.  Take note of that for when you want to ssh in
4. Replace the image ID in the command with the ID of the image you want eg the Ubuntu 18.04 ID `afccf48a-9426-4618-86dc-0ceb636f0169` would be replaced with `156f4c28-d42d-45a7-8625-616ce5b91392` for Centos
5. Run the command and the image you want should be created


#### Further image configuration - eg adding volumes and security groups  
These can be done via the CLI tool.  See the the [man page here](https://docs.openstack.org/python-openstackclient/pike/cli/man/openstack.html)

Or they can be done after the instance has been created via the web interface.
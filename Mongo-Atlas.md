# **1: Mongodb Website Setup**

Go to [mongodb](https://www.mongodb.com/) and select `Create`, follow the instruction until you are back at the dashboard.

![Dashboard.](https://github.com/ServerScout-bust-cosmic-trespass/.github/blob/main/Assets/deployments%20Atlas.png?raw=true)

----
# **2: Connect to the cluster**

Then select `Connect`>`MongoDB Drivers`>`Driver` (select python)>`Version` (select the correct version)>Copy the text provided and replace `<password>` with your password.

![Copy text in highlighted area](https://github.com/ServerScout-bust-cosmic-trespass/.github/blob/main/Assets/driver%20connect.png?raw=true)


----
# **3: Paste The Link**

Paste the new link into ```MONGO_URL = "LINK GOES HERE"``` in privVars.py

----
# **4: Network Access**

In the database deployments page, on the left menu select `Network Access`:

![Select the button on the left](https://github.com/ServerScout-bust-cosmic-trespass/.github/blob/main/Assets/deployments%20Atlas%20Network%20Access.png?raw=true)

Then select `ADD IP ADDRESS` and enter your WAN ip address.
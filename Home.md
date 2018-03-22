Welcome to the nuage-connector wiki!

All credit goes to the Technical Business Development team!

Please note any issues so they can be resolved.

The connector has 4 repositors based on API version use:

    - Nuage API 3_0 - Palo Alto Networks API 8_0
    - Nuage API 3_2 - Palo Alto Networks API 8_0
    - Nuage API 4_0 - Palo Alto Networks API 7_0
    - Nuage API 4_0 - Palo Alto Networks API 8_0
    - Nuage API 4_0 - Palo Alto Networks API 8_1
    - Nuage API 5_0 - Palo Alto Networks API 8_0
    - Nuage API 5_0 - Palo Alto Networks API 8_1
   
    - The master branch is 4_0_8_0


-----------------------------
Code Purpose:

    - A service that translates VM information taken from 
     Nuage VSD into PAN-OS DAG calls



_Supported_

    - The code current supports 1 Nuage VSD Domain.
    - VM-Series should be pre-deployed


_Known Issues and Work Arounds_

    - The Dynamic Address Group needs to be placed in a policy to automatically update the IP addresses.  If it is not in a policy the Dynamic Address Group 
    - Due to PEP 476 -- Enabling certificate verification by default "SSL Certificate Verify Fail" -- Self Signed Certificates will fail.  To work around this there are 2 options:
          -- from the cli where running python code type : export PYTHONHTTPSVERIFY=0
          -- Install the root certificate for the self-signed certificate locally


----------------------------


run_connector - Inside run_connector

    - Change the following things for your local environment
        - Nuage VSD IP address
        - Palo Alto Networks IP Address
        - Nuage VSD Domain (use Postman if not familiar with API's)
            - To get the API Key from Nuage run the following API 
              (I recommend using postman to get the authorization headers basic auth
            - Get the API key
              
              curl -k --request GET --url 'https://x.x.x.x:8443/nuage/api/v4_0/me' --header 'Authorization: Basic Y3Nwcm9vdDpj056045044' --header 'X-Nuage-Organization: CSP' 
            
            - To get the domain - replace authorization value with the basic auth key 
              curl -k --request GET --url 'https://x.x.x.x:8443/nuage/api/v4_0/domains/' --header 'Authorization: Basic R1Lwcm9vdDpkOTViOTVhNi0wMWFjLTQ0MjAtYjRjMy04NGFkOTA5Nzc4UdF=' --header 'X-Nuage-Organization: CSP' 


        - Install Python, pip, virtualenv
        - Clone Repository
        - Install requirements.txt
        - Modify run_connector
----------------------------

Installation:

-----------------------------


     - Install Python (Ubuntu example)
       
       First test if python is install and if it is installed with python2.7.x go to the virtualenv install is a venv is desired


-----------------------------


       python --version


-----------------------------

       Dependencies
       If unsure if dependencies are missing, do these three commands, otherwise jump to the next section 

       sudo apt-get install build-essential checkinstall
       sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
       sudo apt-get install python-dev


------------------------------


       -Install Python2.7

       sudo add-apt-repository ppa:fkrull/deadsnakes
       sudo apt-get update
       sudo apt-get install python2.7


-------------------------------


      - Install PIP and virtualenv (ubuntu example)


-------------------------------
       
    
       sudo apt-get install python-setuptools python-dev build-essential
       sudo easy_install pip 
       sudo pip install --upgrade virtualenv 


---------------------------------
      - Acitvate virtual environment
---------------------------------


     virtualenv -p python nuage-connector
     source nuage-connector/bin/activate


-----------------------------------
       - Clone nauge-connector repository
-----------------------------------


       git clone https://github.com:PaloAltoNetworks/nuage-connector -b 4_0_8_0
or
       git clone git@github.com:PaloAltoNetworks/nuage-connector.git (for SSH)


------------------------------------
        - Install requirementst.txt
------------------------------------


        cd to cloned director
        pip install -r requirements.txt


-------------------------------------
        - Run the code after modifying run_connector
-------------------------------------

       ./run_connector

--------------------------------------
        - Issues starting?
          
          pip install eventlet
   
          pip install pan-python

          ./run_connector

          *TLS1.0 is not supported by default due to the heartbleed vulnerability.  
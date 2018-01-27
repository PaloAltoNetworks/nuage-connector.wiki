Welcome to the Nuage-connector wiki!

All credit goes to the Technical Business Development team!

The connector has 4 repositors based on API version use:
    - Nuage API 3_0 - Palo Alto Networks API 7_0
    - Nuage API 3_0 - Palo Alto Networks API 8_0
    - Nuage API 3_2 - Palo Alto Networks API 7_0
    - Nuage API 3_2 - Palo Alto Networks API 8_0
    - Nuage API 4_0 - Palo Alto Networks API 7_0
    - Nuage API 4_0 - Palo Alto Networks API 8_0
    - Nuage API 5_0 - Palo Alto Networks API 8_0
   
    - The master branch is 4_0 - 8_0


-----------------------------
Supported Domains

The code current supports 1 Nuage VSD Domain.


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


----------------------------

Installation:

-----------------------------


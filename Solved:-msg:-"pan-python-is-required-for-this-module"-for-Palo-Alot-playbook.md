<img width="882" alt="Screenshot 2022-12-24 at 12 45 14 PM" src="https://user-images.githubusercontent.com/13005984/209449331-739da6f1-42bc-4673-a829-225004aea7b2.png">

If you are receiving this error do the following to fix. 

1. Install the following command 
```
sudo apt install pip-python 
```

2. Install Pan-python 
```
sudo apt install pan-python
```

3. Check to ensure that ansible is talking to the Palo alto host. 
```
--- 
-
 hosts: firewall
 connection: local
 gather_facts: false
 
 vars:
  provider:
#this is your PAFW IP Address
   ip_address: {{ your_ip_address }}
   username: admin
   passworkd: GenDyn1234

 collections:
  - paloaltonetwork.panos
  
 tasks:
  - name: check if ready
    panos_check:
     ip_address:  {{ your_ip_address }}
 ```


***

Once you have a playbook read to run this should be the output based on the request from Ansbile server. 
<img width="627" alt="Screenshot 2022-12-24 at 12 54 35 PM" src="https://user-images.githubusercontent.com/13005984/209449534-daae67ee-dfa9-456c-8a05-85af4d055548.png">




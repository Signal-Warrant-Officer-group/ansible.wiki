### If you get this error. Here is the solution using a Ubuntu server. 



<img width="655" alt="Screenshot 2022-12-22 at 12 48 41 PM" src="https://user-images.githubusercontent.com/13005984/209214846-dcdad0a6-c6b9-42ae-b909-fb8a6e15c381.png">



###  Add the following statement to /etc/ssh/ssh_config

Ciphers aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc,
    KexAlgorithms diffie-hellman-group1-sha1,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1
    HostKeyAlgorithms ssh-rsa
    PubkeyAcceptedKeyTypes ssh-rsa


<img width="1275" alt="Screenshot 2022-12-22 at 12 53 39 PM" src="https://user-images.githubusercontent.com/13005984/209215635-0e26553c-8f94-4e67-8251-4ed6e73f5c14.png">


### After adding the following statement. Ensure you can ssh into devices to ensure remote access is accessible. 
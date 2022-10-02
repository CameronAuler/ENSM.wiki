The first step in retrieving the security logs for the SIEM is to establish a connection to transfer security logs over a network from any server to the SIEM server. First, we need to establish a connection between two systems using a Python client-to-server script pair. The server script opens a port on the system it is running on and acts as the server listening on that open port. The client script runs on another system and establishes a connection to the server's open port by opening a port of its own. The connection will be TCP because it establishes a secure data connection.

### [Client Script](https://github.com/CameronAuler/ENSM/blob/8f150b7759a2a37d4dc3302783bb624546a49ec2/Code/client.py)
```
#client.py
import socket
my_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
host = "localhost" # "127.0.1.1"
port = 8000
my_socket.connect((host, port))
while True:
    message_to_send = input("Enter your message : ")
    my_socket.send(message_to_send.encode())
```

### Resources
- [Python3 For Pentesting - Developing A TCP Server & Understanding Sockets](https://www.youtube.com/watch?v=2P8s_KV51rM)
- [Python3 For Pentesting - Developing A TCP Client](https://www.youtube.com/watch?v=xbeNk-UQ0kE)
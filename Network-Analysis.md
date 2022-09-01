## Lab Setup
* Navigate to the course repository `2022-tic4301-material` and enter the command 
  ```
  vagrant up
  ```
* Login to the Kali Virtual Machine using username **vagrant** and password **vagrant**

## Tutorial
* `whois` command can be used to lookup/search for any information in a WHOIS database which widely stores the registered users of an Internet resource, such as a domain name or an IP address block.
  ```
  whois google.com
  ```
* `nslookup` finds information about a named domain. By default, nslookup translates a domain name to an IP address 
  ```
  nslookup google.com
  ```
* `netstat` command is a networking tool used for troubleshooting and configuration, that can also serve as a monitoring tool for connections over the network. 
  ```
  netstat -i       ## to view interfaces
  netstat -antp    ## to view all established connections in different ports in network
  ```
* `route` command in Linux is used when we view the routing table information for a specific address.
  ```
  route
  ```
### Wireshark 
* Copy the pcap file to home folder for inspection 
  ```
  cp /vagrant/FTPlogin.pcapng .
  ```
  ![pcap-copy](img/pcap-copy.png)
* Open the file in wireshark for inspection and Analysis
  ```
  wireshark FTPlogin.pcapng
  ```
* To view the statistics of the packets in the pcap file, select statistics -> Protocol Hierarchy
  ![pcap-stats](img/pcap-stats.png)
  From the statistics we notice that majority of packets are IPv4 (87%) and TCP packets (67%)
  **FTP** is the application layer protocol present in the pcap file 

* To analyze FTP traffic we search for `ftp` in the capture filter of the wireshark
  ![pcap-ftp](img/pcap-ftp.png)

* In the list of packets for FTP, we select the first packet. Right click and select Follow -> TCP stream to view application protocol information for FTP packets
  ![pcap-stream](img/pcap-stream.png)

* We observe sensistive information like passwords in the pcap file. 
  ![pcap-pwd](img/pcap-pwd.png)
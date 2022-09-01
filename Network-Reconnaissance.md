## Lab Setup
* Navigate to the course repository `2022-tic4301-material` and enter the command 
  ```
  vagrant up
  ```


## Tutorial
* Login to Kali and Windows VM using the username **vagrant** and password **vagrant**

### Testing the network connections
* On your Windows VM desktop, Click on the search(magnifying glass) icon. In the Search box, type **CMD** ("Command Prompt") is found, as shown below. Click "Command Prompt".

* In the Command Prompt window, execute the command, as shown below.
  ```
  ping google.com
  ```
  ![ping-output](img/win-ping-output.png)
You should see the response, as shown below. 

* In the Command Prompt window, execute this command, and find your IP address, as shown below.as shown below.
  ```
  ipconfig
  ```
  ![ipconfig-output](img/win-ipconfig-output.png)
* Click on the magnifying glass icon, Type **FIREWALL**, In the Search results, click "Windows Firewall", as shown below.
  ![win-firewall](img/win-firewall.png)
* In the **Windows Firewall** window, on the left side, click "Turn Windows Firewall on or off". Check both of the boxes "Turn off Windows Firewall (not recommended)", as shown below. and Click **OK**.
  ![win-firewall-off](img/win-firewall-off.png)

* On your Kali Linux desktop, at the top click the Terminal icon, to open a Terminal window.

* In the Terminal window, execute the command, as shown below, _[Note: Use IP address of your Windows Server 2016 machine]_
  ```
  ping 192.168.33.10
  ```
  After a few seconds, press Ctrl+C to stop the pings.
  ![ping-output](img/ping-output.png)

### Configuring Network Services
* At the lower left of the Windows desktop, click on the search icon. Type **Control Panel** and Open Control Panel.
  In Control Panel window, in the "Programs" section, click "Turn Windows features on or off". Server Manager window launches, as shown below.

* In the "Before you begin" box, click **Next**. 
* In the "Select installation type" box, click **Next**.
* In the "Select destination server" box, click **Next**.
* In the "Select server roles" box, check "Remote Desktop Services" and "DNS Server", as shown below.


  A box pops up, asking "Add features that are required for DNS Server?". Click "Add Features". Click **Continue**.

* In the "Select server roles" box, click **Next**.
* In the "Features" box, click **Next**.
* In the "Remote Desktop services" box, click **Next**.
* In the "Select role services" box, check "Remote Desktop Session Host", as shown below.
  ![win-services](img/win-services.png)
* In the "Select role services" box, click **Next**.
* In the "DNS Server" box, click **Next**.
* A box pops up, asking "Add features that are required for Remote Desktop Session Host?". Click "Add Features".
  ![win-services-remote](img/win-services-remote.png)
* In the "Confirm installation selections" box, click **Install**. Wait for the "Installation progress" to finish, as shown below. Then click **Close**.


### Network Scanning
* In your Kali machine, in a Terminal window, execute this command, _[Note: Use IP address of your Windows Server 2016 machine]_
  ```
  nmap 192.168.33.10
  ```


* Execute the command as shown below to scan all the UDP ports in windows server 
  ```
  nmap -sU 192.168.33.10
  ```

* In the Windows desktop, click the search icon and Type **FIREWALL**. In the search results, click "Windows Firewall". In the Windows Firewall window, on the left side, click "Turn Windows Firewall on or off".
  Check both of the buttons "Turn on Windows Firewall", and both the boxes labelled "Block all incoming connections...", as shown below. Click **OK**.
  ![win-firewall-on](img/win-firewall-on.png)

* In your Kali machine, in a Terminal window, execute this command, _[Note: Use IP address of your Windows Server 2016 machine]_
  ```
  nmap 192.168.33.10
  ```

* In your Kali machine, in a Terminal window, execute this command to discover all the services in the server behind a firewall, _[Note: Use IP address of your Windows Server 2016 machine]_
  ```
  nmap -sS 192.168.33.10
  ```

* * In your Kali machine, in a Terminal window, execute this command to discover the operating system of the server behind a firewall, _[Note: Use IP address of your Windows Server 2016 machine]_
  ```
  nmap -O 192.168.33.10
  ```

## References
* [nmap-cheatsheet](https://www.stationx.net/nmap-cheat-sheet/)

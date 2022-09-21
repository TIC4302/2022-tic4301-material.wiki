## Browser Setup 
### Useful Extensions
* **FoxyProxy** - FoxyProxy is an advanced proxy management tool that is used for redirecting HTTP requests from Firefox to BurpSuite for analysis
* **Wapplyzer** - Wapplyzer is used for identifying the technology stack used in web applications
* **RetireJS** - RetireJS is used for scanning websites for any known vulnerabilities in Javascript (JS) libraries used in the application <br>
  
***Optional***
* **Cookie Editor** - Cookie-Editor allows you to create, edit and delete a cookie for the web applications.
    
## Enumeration 
### dirsearch 
`dirsearch` gives users the opportunity to perform a complex web content discovering, with many vectors for the wordlist, high accuracy, impressive performance, advanced connection/request settings, modern brute-force techniques and nice output.

```
dirsearch -u http://192.168.56.110:8080
```

Use the command below to exclude/filter any error codes to not show in the output, for example to filter HTTP error codes 403, 404. 
```
dirsearch -u http://192.168.56.110:8080 -x 403,404
```

### OWASP ZAP
**Configuring ZAP Setup**
* Launch ZAP and Click on the `+` tab to open up the scripts tab<br>
  ![zap-scripts](img/zap-scripts.png)<br>

  Right click on **Authentication** row and select **New Script**<br>
  ![zap--auth-script](img/zap-auth-script.png)<br>

  Fill in the dialog box with information given below. The click on **Save**.
  - Script Name: **DVWA Auth**
  - Type: **Authentication**
  - Script Engine: **Oracle Nashorn**
  - Load on Start: **Enabled**
  
* A new tab called Script Console is opened which is where we will place the following code.
  ```
  function authenticate(helper, paramsValues, credentials) {
    var loginUrl = paramsValues.get("Login URL");
    var csrfTokenName = paramsValues.get("CSRF Field");
    var csrfTokenValue = extractInputFieldValue(getPageContent(helper, loginUrl), csrfTokenName);
    var postData = paramsValues.get("POST Data");
    postData = postData.replace('{%username%}', encodeURIComponent(credentials.getParam("Username")));
    postData = postData.replace('{%password%}', encodeURIComponent(credentials.getParam("Password")));
    postData = postData.replace('{%' + csrfTokenName + '%}', encodeURIComponent(csrfTokenValue));
    var msg = sendAndReceive(helper, loginUrl, postData);
    return msg;
  }
  function getRequiredParamsNames() {
    return [ "Login URL", "CSRF Field", "POST Data" ];
  }
  function getOptionalParamsNames() {
    return [];
  }
  function getCredentialsParamsNames() {
    return [ "Username", "Password" ];
  }
  function getPageContent(helper, url) {
    var msg = sendAndReceive(helper, url);
    return msg.getResponseBody().toString();
  }
  function sendAndReceive(helper, url, postData) {
    var msg = helper.prepareMessage();
    var method = "GET";
    if (postData) {
        method = "POST";
        msg.setRequestBody(postData);
    }
    var requestUri = new org.apache.commons.httpclient.URI(url, true);
    var requestHeader = new org.parosproxy.paros.network.HttpRequestHeader(method, requestUri, "HTTP/1.0");
    msg.setRequestHeader(requestHeader);
    helper.sendAndReceive(msg);
    return msg;
  }
  function extractInputFieldValue(page, fieldName) {
    // Rhino:
    //var src = new net.htmlparser.jericho.Source(page);
    // Nashorn:
    var Source = Java.type("net.htmlparser.jericho.Source");
    var src = new Source(page);
    var it = src.getAllElements('input').iterator();
    while (it.hasNext()) {
        var element = it.next();
        if (element.getAttributeValue('name') == fieldName) {
            return element.getAttributeValue('value');
        }
    }
    return '';
  }
  ```
* Go back to the **Sites** tab and double click on **Default Context** to bring up the Context dialog box <br>
  ![zap-context](img/zap-context.png) <br>
 Click on the **Add** button and enter in the context `\Qhttp://192.168.56.110:8080/\E.*`which is a regular expression andClick the **Add** button

* Similarly Go to **Exclude from Context** and add in the 3 entries as shown below
  ```
  \Qhttp://192.168.56.110:8080/login.php\E
  \Qhttp://192.168.56.110:8080/logout.php\E
  \Qhttp://192.168.56.110:8080/setup.php\E
  ```
* Go to **Authentication** section 
  - Change from **Manual Authentication** to **Script-based Authentication**. Select the **DVWA Auth** script and click on **Load** button
  - After clicking on **Load** button, you will see some new fields. The **Login URL, CSRF** Field and **Post Data** fields which are specified by the authentication script that we created earlier in the `getRequiredParamsNames()` function. Fill in the fields with the values below. 
    - Login URL: `http://192.168.56.110:8080/login.php`
    - CSRF Field: `user_token`
    - POST Data: `username={%username%}&password={%password%}&Login=Login&user_token={%user_token%}`
    - Regex pattern identified in Logged in response messages: `\Q<a href="logout.php">Logout</a>\E`
    - Regex pattern identified in Logged out response messages: `(?:Location: [./]*login\.php)|(?:\Q<form action="login.php" method="post">\E)`
* Go to the **Users** section and click on the **Add** button. Add in the administrator login as shown below.
  - Username : **admin**
  - Password : **password**

  > Provide a **User Name** to store the credentials for example **admin**

* Go to **Forced User** section and ensure that **admin** user that we have created above is selected and click **OK** button. 

### Vulnerablity Scanning 
* Ensure you enable Forced User by clicking on the Forced User icon in the toolbar
  ![zap-forced-user](img/zap-forced-user.png)

* [Optional] And at the bottom panel, click on the `+` icon to add in the Output and Spider tabs
 ![zap-output](img/zap-output.png)

* Select **Automated Scan** and enter the following details
  * URL to Attack: `http://192.168.33.110:8080/`
  * Use traditional spider: `Enabled`
  * Use ajax spider: `Enabled`
  
* Click **Attack** to perform a vulnerability scan on the web applicaiton. **Alerts** Tab contain the list of vulnerabilities identified by OWASP ZAP

## BurpSuite 
The Burp Suite is used to perform Web application pen-testing and security inspecting. We focus on the free version which is pre-installed in the Kali Operating System. 
The Burp Suite can act as an interrupting proxy and also captures traffic between an internet browser and a web server.

**Setup the Proxy**
First, start the Burp Suite and check the options under the **Options** sub-tab.
* Ensure IP is `127.0.0.1` IP and the port is `8080`.
* Ensure that the Intercept is `ON`.
* Open Firefox and click on the **FoxyProxy** extension. Go to the **Options** tab, Click on **+ Add** option and enter the following details
  * Title : `Burp`
  * ProxyType: `HTTP` 
  * Proxy IP address: `127.0.0.1` 
  * Port: `8080`
  > Proxy IP and Port should match with IP address and Port in BurpSuite
* After the proxy setup, upon entering the URL `http://192.168.56.110:8080/` in the URL bar of the browser. We can observe that the requests are captured by Burp Suite before sending to the web server.
* In the **Burp Suite**, we can see request options. Click **forward** to send the request to web server.
  
The other tabs in the Burpsuite are 
* **Intruder**: It is used to perform automated requests and brute forces on pages with customizable payloads.
* **Repeater**: It is used to control and divert all requests for inspection and replay attacks.
* **Comparer** and **decoder**: Both are utilized for misc purposes during a penetration test for example to compare request/responses, URLencode/decode and Base64 encode operations.
* **Extender**: Allows to easily install cusotm plugins to get customize the functionality of burpsuite.

## Common Web Vulnerabilities

### Cross-Site Scripting (XSS)

### Security Misconfiguration

### SQL Injection

**Blind SQL Injection**

### Broken Access Control

## References
* [OWASP ZAP DVWA](https://www.zaproxy.org/faq/details/setting-up-zap-to-test-dvwa/)
* [Burp Suite Pentesting Methodology](https://portswigger.net/burp/documentation/desktop/penetration-testing)

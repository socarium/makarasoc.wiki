## Wazuh Preparation

* Access from your browser App, default username and password is:

URL: `https://<your-ip-address>`

Username: `admin`

Password: `SecretPassword`

---

### 1. Deploy an Agent

1. Login into Wazuh.

![](https://github.com/socarium/images/blob/main/images/Pwazuh2.png)

2. Observe the home of the wazuh.

![](https://github.com/socarium/images/blob/main/images/Pwazuh3.png)

3. Find `Server Management` >> `Endpoints Summary`.

![](https://github.com/socarium/images/blob/main/images/Pwazuh5.png)

4. Select `Deploy New Agent`

![](https://github.com/socarium/images/blob/main/images/Pwazuh6.png)

5. Fill in the details information about agent.

![](https://github.com/socarium/images/blob/main/images/Pwazuh7.png)

6. Select Operating system that agent will deployed, and add IP address of wazuh server.

* For better visibility of `Wazuh` you need to install `sysmon` into your Windows or Linux clients.
  * [Sysmon for Windows](https://learn.microsoft.com/id-id/sysinternals/downloads/sysmon)
  * [Sysmon fo Linux](https://github.com/microsoft/SysmonForLinux)
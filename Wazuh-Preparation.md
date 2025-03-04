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

* Recommendation to add `sysmon` into your Windows or Linux clients.

  * [Sysmon for Windows](https://learn.microsoft.com/id-id/sysinternals/downloads/sysmon)

  * [Sysmon fo Linux](https://github.com/microsoft/SysmonForLinux)

---

### 2. Import Wazuh Dashboard

1. Open `menu` and select `Dashboard Management` -> `Dashboard Management`.

![](https://github.com/socarium/images/blob/main/images/dashboard1.png)

2. Select `Saved Object` and select import in the top left page.

![](https://github.com/socarium/images/blob/main/images/dashboard2.png)

3. Select `import` box, and find the `ndjson` file that already downloaded.

![](https://github.com/socarium/images/blob/main/images/dashboard3.png)

* If you couldn't find it, please download from [here](https://github.com/socarium/makarasoc/blob/main/modules/wazuh/makarasoc.ndjson).

4. Import `ndjson` file.

![](https://github.com/socarium/images/blob/main/images/dashboard4.png)

5. Once the import process is finish, click `done`.

![](https://github.com/socarium/images/blob/main/images/dashboard5.png)

6. Select `MakaraSOC` to start display the dashboard.

![](https://github.com/socarium/images/blob/main/images/dashboard6.png)
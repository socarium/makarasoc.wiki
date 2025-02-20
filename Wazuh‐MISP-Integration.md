This guide provides step-by-step instructions to integrate **Wazuh**, an open-source security monitoring platform, with **MISP**, a threats sharing platform. By integrating these tools, organizations can enhance their security posture by correlating threat intelligence, log analysis, and incident response workflows.

---

* Open MISP in the browser app `https://<IP Address>:10443` to get the API key.

* Go to the `Administration` >> `List Auth Keys`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp3-edit.png)

* Select `Add authentication key` to generate new API key.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp4-edit.png)

* Fill in the page with your information and `submit` the information.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp5.png)

* Here is the example: 

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp6.png)

* Copy the API key into your note apps or something else, and select `I have noted down my key, take me back now`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp7-edit.png)

* The notification has shown that `AuthKey Added`

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp8.png)

We will back into terminal to add and edit configuration that needed for integration.

* Edit the integration script with your editor app. 

```bash
nano modules/wazuh/custom-misp.py
```

* Find this configuration in that script:

```python
misp_base_url = "https://**your misp instance and port**/attributes/restSearch/"
misp_api_auth_key = "*Your API Key"
```

* Replace `your misp instance and port` and `Your API Key` with your real MISP ip:port and MISP API key.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp1.png)

* Here is the example:

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp2-edit.png)

* Press `ctrl + o` and `Enter` in your keyboard for confirm it.

* Press `ctrl + x` to exit the text editor.

* Edit `wazuh_manager.conf` with your editor app.

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```

* Add this script into `wazuh manager configuration`. 

```python
 <!-- MISP integration -->
 <integration>
    <name>custom-misp.py</name>
    <group>sysmon_event1,sysmon_event3,sysmon_event6,sysmon_event7,sysmon_event_15,sysmon_event_22,syscheck</group>
    <alert_format>json</alert_format>
 </integration>
```

* Please follow this example:

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp9-edit.png)

* Press `ctrl + o` and `Enter` to confirm it.

* Press `ctrl + x` to exit the editor app.

* Last steps you need to execute the `main.sh`.

```bash
./main.sh
```

* Select `I'am New to This` or `I Know What I'm Doing`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu1.png)

* Select `Tools Configurations`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu4.png)

* Select `Integration Wazuh - MISP`.

![](https://github.com/socarium/images/blob/main/images/misp1.png)

* Once process is finish, verify wazuh services.

![](https://github.com/socarium/images/blob/main/images/misp2.png)

* Verify Wazuh services for check the configuration works properly.

```bash
sudo docker-compose -f wazuh-docker/single-node/docker-compose.yml ps -a
```

![](https://github.com/socarium/images/blob/main/images/misp3.png)

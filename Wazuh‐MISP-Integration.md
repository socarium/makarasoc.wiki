This guide provides step-by-step instructions to integrate **Wazuh**, an open-source security monitoring platform, with **MISP**, a threats sharing platform. By integrating these tools, organizations can enhance their security posture by correlating threat intelligence, log analysis, and incident response workflows.

---

1. Open MISP in the browser app `https://<IP Address>:10443` to get the API key.

2. Go to the `Administration` >> `List Auth Keys`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp3-edit.png)

3. Select `Add authentication key` to generate new API key.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp4-edit.png)

4. Fill in the page with your information and `submit` the information.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp5.png)

Here is the example: 

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp6.png)

5. Copy the API key into your note apps or something else, and select `I have noted down my key, take me back now`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp7-edit.png)

6. The notification has shown that `AuthKey Added`

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp8.png)

We will back into terminal to add and edit configuration that needed for integration script.

7. Edit the integration script with your editor app. 

```bash
nano modules/wazuh/custom-misp.py
```

* Find this configuration in that script:

```python
misp_base_url = "https://**your misp instance and port**/attributes/restSearch/"
misp_api_auth_key = "*Your API Key"
```

8. Replace `your misp instance and port` and `Your API Key` with your real MISP `ip:port` and `MISP API Key`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp1.png)

Here is the example:

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-misp2-edit.png)

* Press `ctrl + o` and `Enter` in your keyboard for confirm it.

* Press `ctrl + x` to exit the text editor.

9. Edit `wazuh_manager.conf` with your editor app.

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```

10. Copy this script into `wazuh_manager.conf`. 

```python
 <!-- MISP integration -->
 <integration>
    <name>custom-misp.py</name>
    <group>sysmon_event1,sysmon_event3,sysmon_event6,sysmon_event7,sysmon_event_15,sysmon_event_22,syscheck</group>
    <alert_format>json</alert_format>
 </integration>
```

Please follow this example:

![](https://github.com/socarium/images/blob/main/images/waz-misp.png)

* Press `ctrl + o` and `Enter` to confirm it.

* Press `ctrl + x` to exit the editor app.

11. Last steps you need to execute the `main.sh`.

```bash
./main.sh
```

12. Select `I'am New to This` or `I Know What I'm Doing`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu1.png)

13. Select `Tools Configurations`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu4.png)

14. Select `Integration Wazuh - MISP`.

![](https://github.com/socarium/images/blob/main/images/waz-misp2.png)

15. Once process is finish, verify wazuh services.

![](https://github.com/socarium/images/blob/main/images/misp2.png)

16. Verify Wazuh services for check the configuration works properly.

```bash
sudo docker-compose -f wazuh-docker/single-node/docker-compose.yml ps -a
```

![](https://github.com/socarium/images/blob/main/images/misp3.png)

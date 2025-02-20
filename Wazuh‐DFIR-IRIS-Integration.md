This guide provides step-by-step instructions to integrate **Wazuh**, an open-source security monitoring platform, with **DFIR-IRIS**, a digital forensics and incident response (DFIR) platform. By integrating these tools, organizations can enhance their security posture by correlating threat intelligence, log analysis, and incident response workflows.

---

* Open integration script.

```bash
nano modules/wazuh/custom-iris.py
```

* Modify the script on `"alert_source_link":` with your DFIR-IRIS IP Address.

```python
payload = json.dumps({
        "alert_title": alert_json.get("rule", {}).get("description", "No Description"),
        "alert_description": alert_details,
        "alert_source": "Wazuh",
        "alert_source_ref": alert_json.get("id", "Unknown ID"),
        "alert_source_link": "https://<IP ADDRESS>/app/wz-home",  # Replace with actual Wazuh dashboard IP address
        "alert_severity_id": severity,
        "alert_status_id": 2,  # 'New' status
        "alert_source_event_time": alert_json.get("timestamp", "Unknown Timestamp"),
        "alert_note": "",
        "alert_tags": f"wazuh,{alert_json.get('agent', {}).get('name', 'N/A')}",
        "alert_customer_id": 1,  # '1' for default 'IrisInitialClient'
        "alert_source_content": alert_json  # raw log
    })
```

* Once finish, press `ctrl + o` to save it and `Enter` to confirmed.

* Press `ctrl + x` to quit from editor app.

* Open the Wazuh configuration file:

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```

* Configure Wazuh to forward alerts to DFIR-IRIS by copy this script:

```python
<!-- IRIS integration -->
<integration>
  <name>custom-iris.py</name>
  <hook_url>https://<IRIS_IP_ADDRESS>/alerts/add</hook_url>
  <level>5</level>
  <api_key><IRIS_API_KEY></api_key> <!-- Replace with your IRIS API key -->
  <alert_format>json</alert_format>
</integration>
```

* Ensure the script copied between `<ossec_config>` and `</ossec_config>` tag

* Collect API Key information from your DFIR IRIS. Access your IRIS page from your browser App (`https://<IP Address>:8443`).

* Next to the top left beside of Administrator logo, there is a drop down arrow.

![](https://github.com/socarium/images/blob/main/images/iris1.png)

* Select **"My Settings"** to open Administrator profil page.

![](https://github.com/socarium/images/blob/main/images/iris2.png)

* Copy API Key DFIR-IRIS and add your DFIR-IRIS IP Address into the script.

![](https://github.com/socarium/images/blob/main/images/iris3.png)

* Please follow the example below:

![](https://github.com/socarium/images/blob/main/images/iris4.png)

* Press `ctrl + o` and `Enter` for save the editing file.

* Press `ctrl + x` to quit from editor app.

* Execute `main.sh` to finish the configuration.

```bash
./main.sh
```

* Select `I'm New to This` or `I Know What I'm Doing`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu1.png) 

* Select `Tools Configurations`.

The example picture using `I'm New to This`.

![](https://github.com/socarium/images/blob/main/images/menu4.png)

* Select `Integration Wazuh - DFIR IRIS`.

![](https://github.com/socarium/images/blob/main/images/iris5.png)

* Once the process is finish. Verify Wazuh services.

![](https://github.com/socarium/images/blob/main/images/iris6.png)

* Verify Wazuh services to check the integration is works.

```bash
sudo docker-compose -f wazuh-docker/single-node/docker-compose.yml ps -a
```

![](https://github.com/socarium/images/blob/main/images/iris7.png)









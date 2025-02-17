This guide provides step-by-step instructions to integrate **Wazuh**, an open-source security monitoring platform, with **DFIR-IRIS**, a digital forensics and incident response (DFIR) platform. By integrating these tools, organizations can enhance their security posture by correlating threat intelligence, log analysis, and incident response workflows.

---

* Open the Wazuh configuration file:

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```

* Configure Wazuh to forward alerts to DFIR-IRIS by copy this script:

```python
<!-- IRIS integration -->
<integration>
  <name>integration-iris.py</name>
  <hook_url>https://<IRIS_IP_ADDRESS>/alerts/add</hook_url>
  <level>7</level>
  <api_key><IRIS_API_KEY></api_key> <!-- Replace with your IRIS API key -->
  <alert_format>json</alert_format>
</integration>
```

* Ensure the script copied between <ossec_config> and </ossec_config> tag

* Please refer to this example:


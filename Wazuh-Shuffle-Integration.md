The Wazuh unified XDR and SIEM platform now has out-of-the-box integration with Shuffle SOAR. Shuffle is a general-purpose security automation platform.

---

1. Open Shuffle workflow named Wazuh integration test and copy webhook url.


2. Open `wazuh_manager.conf` file.

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```

3. Copy this script into the `wazuh_manager.conf` file.

```python
<integration>
  <name>shuffle</name>
  <hook_url>http://<YOUR_SHUFFLE_URL>/api/v1/hooks/<HOOK_ID></hook_url>
  <level>5</level>
  <alert_format>json</alert_format>
</integration>
```

You simply need to add the copied webhook URI in between the <hook_url>.

`name:` is the name of the and integration.

`hook_url:` the webhook url in order to request reception.

`level:` captures only level 5 and above or you can use `<rule_id>` `</rule_id>` as integration script.

`alert_format:` response in json format rest API.



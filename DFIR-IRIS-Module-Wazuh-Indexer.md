## DFIR-IRIS Module Wazuh Indexer

Use the `Wazuh-Indexer` module to quickly search your logs with Wazuh-Indexer module to spot IoCs. This module is designed to help SOC analysts quickly spot any other endpoints that have the same IoCs associated with their ingested events. 

---

* Select `DFIR IRIS Module Wazuh Indexer`.

![](https://github.com/socarium/images/blob/main/images/indexer1.png)

* Once deployment finish, Access DFIR-IRIS from your Browser App.

![](https://github.com/socarium/images/blob/main/images/indexer2.png)

**Note: ignore error messages**.

![](https://github.com/socarium/images/blob/main/images/indexer2_edit.png)

* Open the DFIR-IRIS via Browser App.

* Navigate to `Advanced -> Modules`.

![](https://github.com/socarium/images/blob/main/images/indexer3.png)

* Add a new module.

![](https://github.com/socarium/images/blob/main/images/indexer4.png)

* Input the Module name: `iris_wazuhindexer_module`

![](https://github.com/socarium/images/blob/main/images/indexer5.png)

* Select `Validate module`.

![](https://github.com/socarium/images/blob/main/images/indexer6.png)

* Configure the module with `Wazuh index` environment.

![](https://github.com/socarium/images/blob/main/images/indexer8.png)

* You can check the credential from Wazuh docker file.

```bash
nano wazuh-docker/single-node/docker-compose.yml
```
![](https://github.com/socarium/images/blob/main/images/indexer7.png)

* Select `enable module`.

![](https://github.com/socarium/images/blob/main/images/indexer9.png)



## Detecting Brute-force

Brute-force is a common attack vector that attackers use to gain unauthorized access to endpoints and services. Services like SSH on Linux endpoints is usually prone to brute-force attacks. Wazuh identifies brute-force attacks by correlating multiple authentication failure events.



![](https://github.com/socarium/images/blob/main/images/brute-force-simulation.png)

---

### Infrastructure Required

| **Endpoint**            | **Description**                                               |
|---------------------------|-------------------------------------------------------------|
| **Ubuntu / Kali Linux**   | Attacker endpoint that performs brute-force attacks.         |
| **Ubuntu 24.04**   | Victim brute-force attack endpoint, it’s required to have an SSH server installed and enabled on this endpoint.|

Perform the following steps to configure the Ubuntu endpoint. This allows performing authentication failure attempts on the monitored victim endpoint.

* On the attacker endpoint, install Hydra and use it to execute the brute-force attack:

```bash
sudo apt update
```

```bash
sudo apt install hydra -y
```

* Clone repository SecLists belong to Daniel Miessler, the process of downloading depend on internet connection.

```bash
git clone https://github.com/danielmiessler/SecLists.git
```

### Attack Simulation

Run Hydra from the attacker endpoint to execute brute-force attacks against the victim endpoint. To do this, replace <victim_ip> with the IP address of the victim endpoint and run the command below:

```bash
sudo hydra -l <username> -P <pass-list.txt> <victim_ip> ssh
```
Here is an example command from the attacker to victim `(username: soc and IP: 192.168.1.12)`.

```bash
sudo hydra -l soc -P SecLists/Passwords/days.txt 192.168.1.12 ssh
```

![](https://github.com/socarium/images/blob/main/images/poc1.png)


Here is the evidence that the victim is already has the Wazuh agent.

![](https://github.com/socarium/images/blob/main/images/poc2.png)

### The Alerts

You can visualize the alerts data in the Wazuh dashboard. To do this, go to the Threat Hunting module and event.

![](https://github.com/socarium/images/blob/main/images/poc3.png)

Evidence alerts from Wazuh to DFIR IRIS.

![](https://github.com/socarium/images/blob/main/images/poc4.png)

DFIR IRIS automatically create a case when specific wazuh rule id got hit.

![](https://github.com/socarium/images/blob/main/images/poc5.png)

The SOAR workflow proces.

![](https://github.com/socarium/images/blob/main/images/SocariumCase1.png)

Evidence the cases that automatically create based on automation shuffle.

![](https://github.com/socarium/images/blob/main/images/poc6.png)

Evidence from discord as notification alert that match with the SOAR workflow.

![](https://github.com/socarium/images/blob/main/images/poc7.png)

As in `MISP intel` if the `IOC` not match with the `MISP Feeds`, the response is `null`.

Here is a notification example if the `IOC` match with `MISP Feeds`.

![](https://github.com/socarium/images/blob/main/images/poc8.png)



 


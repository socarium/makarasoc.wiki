## Velociraptor Preparation

URL: `https://<your-ip-address>:8889`

username: `admin`

password: `socarium`

---

1. Access Velociraptor via your browser app.

![](https://github.com/socarium/images/blob/main/images/pvelo1.png)

2. You can access Velociraptor page.

![](https://github.com/socarium/images/blob/main/images/velo3.png)

3. To add a client, you need to access Velociraptor container folder.

```bash
cd modules/velociraptor/velociraptor/clients/
```

4. List of Velociraptor clients.

```bash
ls -la
```
* Expected output

![](https://github.com/socarium/images/blob/main/images/velo4.png)

* It is free to select the method of transfer file to the client, you can use `scp` or `http server`.

5. Transfer the repacked file to the client.

```python
python3 -m http.server <port>
```

* Example the command.

```python
python3 -m http.server 9999
```
* to terminate the http server `ctrl + c`.

6. Open the server URL `http://<your-velociraptor-ip>:<port-share>` in the client PC.

* Example the URL `http://172.16.1.40:9999`.

7. Download the repacked client app and install it. 

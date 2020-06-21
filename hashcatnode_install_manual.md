HashcatNode can be run on both Windows and Python

Windows limitation:
Only **one** cracking session can be running/paused at a time

Install the pip packages:
```
pip3 install -r requirements.txt
```
If you are running it on Windows, install also the pywin32 package
```
pip3 install pywin32
```

Rename the `settings.ini.sample` file to `settings.ini` and fill the parameters accordingly.

The rules, mask and wordlist directory must be writable by the user running hashcatnode

the hashcatnode can be run simply by running `./hashcatnode.py`

* Create the database (sqlite)
Run the script (HashcatNode folder)
```
./create_database.py
```

* Create the node certificates (Install a Windows version of OpenSSL if you are running HashcatNode on Windows)
```
openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt -days 365 -nodes
```

* HashcatNode can be started manually by:
```
python3 hashcatnode.py
```

* Register as a service (systemd) (linux only)
Edit the systemd/hashcatnode.service file to match your setup, then copy it to /etc/systemd/system/ 

#### Dependencies

- python3
- flask
- flask-basicauth
- peewee
- hashcat >= 3

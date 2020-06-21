# WebHashcat
Hashcat web interface

WebHashcat is a very simple but efficient web interface for hashcat password cracking tool.
It hash the following features:
* Distributed cracking sessions between multiple server (you only need to install HashcatNode on the remote server)
* Cracked hashes are displayed almost as soon as they are cracked
* Cracking session restore (for example after host reboot)
* Upload plaintext files for analytics purposes
* Search patterns through the entire database
* Analytics

Currently WebHashcat supports rule-based and mask-based attack mode

This project is composed of 2 parts: 
- WebHashcat, the web interface made with the django framework 
- HashcatNode, A hashcat wrapper which creates an API over hashcat

## WebHashcat Usage

### Adding rules, masks and wordlists to webhashcat

Go to the Hashcat > Files page, than simply use the upload button to add new files. Note that uploaded files are added to webhashcat but not deployed to nodes yet.

![Rules/Masks/Wordlists](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_files.png)

### Registering a node

The nodes can be simply added and removed on the Node page, you only need to define the ip, port, username and password (as defined in the hashcatnode configuration script).

![Node list](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_node_list.png)

Once a node is registered, click on the node and hit the synchronise button on the top. Rules, Masks and Wordlists should now be uploaded to the node (all files should be green).

![Node](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_node.png)

### Adding a hashfile

In the hashcat page, simply hit the bottom "add" button to upload a new hashfile, after comparing the new hashfile to the centralised potfile (can take a few minutes with huge hashfiles), your hashfile should appear in the list.

### Creating a cracking session

Simply hit the "+" button on the left of the hashfile, then select the desired cracking method. Note that sessions aren't started automatically, you will need to use the "play" button to start them.

![Hashfile list](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_hashfile_list.png)

If you set the cron to 5 minutes, the central potfile will be updated every 5 minutes with newly cracked hashes.

Simply click on the hashfile to view the results, it can take few seconds on huge hashfiles. Note that you can also download the results on both the hashfile list and hashfile views.

![Hashfile details](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_hashfile.png)

### Search for ŝpecific patterns in usernames

Using this functionality you can easily search from client's email addresses in leaks uploaded in webhashcat. Simply provide a string you want to look for in the username and select in which hashfiles you want to look for it. Once the research in the database is done, you should be able to download the results. If you add a new hashfile afterwards, you can simply click on the 'reload' button and WebHashcat will search again in the whole database.

![Searches](https://github.com/hegusung/WebHashcat/raw/master/screenshots/webhashcat_searches.png)

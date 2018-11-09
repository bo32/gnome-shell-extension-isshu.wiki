# The terminal doesn't open
There can be several reasons for this.
## Update the known_hosts file
By default stored in the ~/.ssh folder, this file stores the signatures of the servers you connect to.
If the entry for the host is already in this file with a different signature, iSSHu will not open the prompt.
Edit the **known_hosts** file by using the option in the extension.
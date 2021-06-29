Welcome to the ansible wiki!
https://adamtheautomator.com/ansible-windows/''


https://github.com/ansible/ansible/blob/devel/examples/scripts/ConfigureRemotingForAnsible.ps1
# Ensure LocalAccountTokenFilterPolicy is set to 1
# https://github.com/ansible/ansible/issues/42978
$token_path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
$token_prop_name = "LocalAccountTokenFilterPolicy"

Configure Ansible to user Kerberos
https://michlstechblog.info/blog/linux-kerberos-authentification-against-windows-active-directory/

https://adamtheautomator.com/ansible-windows/
https://adamtheautomator.com/ansible-winrm/ 

copy file from linux to WIndows
pscp.exe <LocalFilePath> <user>@<RemoteHost>:<RemoteDirectory>
https://knowledge.broadcom.com/external/article/178573/how-to-transfer-files-between-a-windows.html


Create inventory file
nano test.ini
https://help.dreamhost.com/hc/en-us/articles/115006413028-Creating-and-editing-a-file-via-SSH 

$ ansible-inventory -i test.ini--list
https://docs.ansible.com/ansible/latest/network/getting_started/first_inventory.html


Sample Inventory file for Kerberos Authentication
===============================
[vmadmin1@azeutlans02 etc]$ sudo vi /home/vmadmin1/invent.ini
[win]
azeutwtest5.child1.contoso.com

[win:vars]
ansible_user=stranger@CHILD1.CONTOSO.COM
ansible_password=xxxxx
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=kerberos

===================================
Note:
For Kerberos, the machine list should be in FQDN instead of IP.
The domain name need to be in upper case in vars

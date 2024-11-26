### Steps
1. Create user in Linux server, e.g. jenkins1
1. Generate SSH key for user `jenkins1`
1. Add "Credentials" in Jenkins
    1. Choose "Kind" as `SSH Username with private key`
    1. Input "Private Key" directly
    1. Input "Passphrase" if any
1. Create a new node in Jenkins
1. Config the node as below and click "Save" button
    1. Input "Remote root directory" as user home path, e.g. `/home/jenkins1`
    1. Choose "Launch method" as `Launch agents via SSH`
    1. Input "Host" with Linux server IP, e.g. `10.0.0.9`
    1. Choose "Credentials" from the user credentials just created in above step
    1. Choose "Host Key Verification Strategy" as `Known hosts file Verification Strategy`, refer to [help doc](https://github.com/jenkinsci/ssh-agents-plugin/blob/main/doc/CONFIGURE.md#host-key-verification-strategy)
1. Update the known_hosts file with below command. For Jenkins server running on Windows, please also check the known_hosts file from `C:\WINDOWS\system32\config\systemprofile\.ssh\known_hosts`
```
ssh jenkins1@10.0.0.9
```
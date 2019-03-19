If you observe following error during docker pull or docker login commands against nnlsdpdocker-repo.inn.intel.com repository:

```
Error response from daemon: Get https://nnlsdpdocker-repo.inn.intel.com/v2/: x509: certificate signed by unknown authority
```

This means that Intel Root CA are not installed on your machine. From this point you have **two** options described below:

### (Option 1) Adding Harbor* registry to insecure registries (Simple, but NOT reccomended)
If for some reasons you don't want to install Intel Root CA on your system, you still have option to use internal docker registry by adding nnlsdpdocker-repo.inn.intel.com to docker [insecure-registries](https://docs.docker.com/registry/insecure/)
  
  *  Edit the `daemon.json` file, whose default location is
      `/etc/docker/daemon.json` on Linux.
  
      If the `daemon.json` file does not exist, create it. Assuming there are no
      other settings in the file, it should have the following contents:
  
      ```json
      {
        "insecure-registries" : ["nnlsdpdocker-repo.inn.intel.com"]
      }
      ```  
  
  * Restart Docker for the changes to take effect by these commands:
      ```sh
      sudo service docker restart
      ```



### (Option 2) Installing Intel Root CA (Recommended)

* Check that you have Base Intel Certs on your systems:

```sh
ll /etc/ssl/certs/Intel*
```

If there are no certs follow instruction below to install it

* Download the certificate in /usr/local/share/ca-certificates

```sh
cd /usr/local/share/ca-certificates
sudo wget -O "IntelSHA2RootChain-Base64.zip" http://certificates.intel.com/repository/certificates/IntelSHA2RootChain-Base64.zip
sudo unzip IntelSHA2RootChain-Base64.zip
sudo rm IntelSHA2RootChain-Base64.zip

sudo wget -O "IntelRootChain-Base64.zip" http://certificates.intel.com/repository/certificates/Intel%20Root%20Certificate%20Chain%20Base64.zip
sudo unzip IntelRootChain-Base64.zip
sudo rm IntelRootChain-Base64.zip
```
 
* Refresh the certificate list

```sh
sudo update-ca-certificates --fresh
```
 
* Verify they are installed

```sh
ll /etc/ssl/certs/Intel*
```

* Restart docker:

```sh
sudo service docker restart
```

## Done, test registry again
 ```sh
  docker login nnlsdpdocker-repo.inn.intel.com
  docker pull nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest
  ```



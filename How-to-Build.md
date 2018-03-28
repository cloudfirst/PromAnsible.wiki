### Environment
```
OS: Ubuntu 16.04 Desktop 64bit
```

### Pre-installed software
```
sudo apt-get install python-pip cdbs quilt libzmq3-dev ansible sshfs sshpass python-yaml 
sudo pip install pyinstaller pexpect pyzmq
```

### Build
```
cd PromAnsible/
dpkg-buildpackage
```
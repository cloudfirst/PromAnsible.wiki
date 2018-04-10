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

### Distribution
```
make publish
```
上面这条命令，会把新生成的deb包，拷贝到[promansible-install](https://github.com/cloudfirst/promansible-Install)安装脚本的指定目录下，方便后续自动化安装
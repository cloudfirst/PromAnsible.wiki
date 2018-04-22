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
PromAnsible配套有ansible安装脚本[promansible-install](https://github.com/cloudfirst/promansible-Install)和ansible扩展脚本[sample-ansible-script-for-promansible](https://github.com/cloudfirst/sample-ansible-script-for-promansible)。

PromAnsible编译出来的deb包，通过make publish命令拷贝到这两个脚本的目录中，以便后续的使用。

具体细节，参考各自的repository的README.md文件
```
mkdir ~/src && cd ~/src
git clone https://github.com/cloudfirst/PromAnsible.git
git clone https://github.com/cloudfirst/promansible-Install.git
git clone https://github.com/cloudfirst/sample-ansible-script-for-promansible.git
cd PromAnsible/
dpkg-buildpackage
make publish
```
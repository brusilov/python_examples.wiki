Welcome to the python_examples wiki!

#### Install Python in Centos 7

```
yum install https://centos7.iuscommunity.org/ius-release.rpm
yum install python36u python36u-pip
python3.6 -m venv my_env
```
#### Upgrade tips
```
pip3.6 list --outdated --format=freeze > requirements.txt
replace == to >=```
pip3.6 install -r requirements.txt --upgrade
pip3.6 install --upgrade requests
```
#### Windows specific
```
python -m pip install --upgrade pip
c:\>python -m --upgrade venv c:\path\to\myenv 
--clear

virtualenv --clear path_to_my_venv
```
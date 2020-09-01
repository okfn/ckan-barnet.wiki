## 1. Install the required packages


- Set up repositories 
Postgresql available on native centos repository is 9.2, and will not work with latest ckan 


`vi /etc/yum.repos.d/CentOS-Base.repo`

Find the `[base]` and `[updates]` sections, enter insert mode by pressing **i**, and insert the `exclude=postgresql*` line in both sections. As a result, your file will look like the following, with new lines:

```ini
...
[base]
name=CentOS-$releasever - Base
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

exclude=postgresql*

#released updates
[updates]
name=CentOS-$releasever - Updates
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=updates&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
exclude=postgresql*
...
```

The PostgreSQL repository includes information for all available PostgreSQL releases. You can see all available packages and versions using the following command:

```bash
yum list postgresql*
```

Choose and install the desired version of PostgreSQL. In this guide, you will use the PostgreSQL 9.6 release.

```bash
yum install -y epel-release
yum update -y
shutdown -r now
```

- Install packages


```bash
yum install -y wget policycoreutils-python python3-devel libpq-dev python3-pip python3-venv git-core java-1.8.0-openjdk maven lsof redis gcc gcc gcc-c++ cmake automake  gmp-devel boost
```
- Install Official Postgresql repository

```bash
yum install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```


- Install global python packages

```bash
pip3 install psycopg2-binary
pip3 install pylons
pip3 install uwsgi
pip3 install supervisor
pip3 install PasteScript
pip3 install PasteDeploy
```


## 2. Setup and Configure a PostgreSQL
To install the PostgreSQL server and required packages use the following command:

```
yum install -y postgresql96 postgresql96-server postgresql96-contrib postgresql96-libs -y
```

Switch over to the postgres account on your server by typing:
```
sudo -i -u postgres

## 3. Install CKAN

First, create a CKAN User. The `ckan` user is created with a shell of `/sbin/nologin` and a home directory of `/usr/lib/ckan`
to mirror what is shown in the [CKAN Deployment](http://docs.ckan.org/en/ckan-2.0/install-from-source.html)  documentation.

`useradd -m -s /sbin/nologin -d /usr/lib/ckan -c "CKAN User" ckan`

Open the newly created directory up for read access so that the content will eventually be able to be served out via
`httpd`.

`chmod 755 /usr/lib/ckan`

Switch to the `ckan` user.

    su -s /bin/bash - ckan

- Install an isolated Python environment, called `default`, to host CKAN from.

```
sudo mkdir -p /usr/lib/ckan/default
sudo chown `whoami` /usr/lib/ckan/default
python3 -m venv /usr/lib/ckan/default
. /usr/lib/ckan/default/bin/activate
``` 

For more details consult the official documentation at https://docs.ckan.org/en/2.9/maintaining/installing/install-from-source.html


- Install the recommended setuptools version and up-to-date pip:
``` 
pip3 install setuptools==44.1.0
pip3 install --upgrade pip
``` 

- Install the CKAN source code into your virtualenv.

``` 
pip install -e 'git+https://github.com/ckan/ckan.git@ckan-2.9.0#egg=ckan[requirements]'
``` 

Deactivate and reactivate your virtualenv, to make sure you’re using the virtualenv’s copies of commands like ckan rather than any system-wide installed copies:

``` 
deactivate
. /usr/lib/ckan/default/bin/activate
``` 





## 5. Setup Apache SOLR


wget https://archive.apache.org/dist/lucene/solr/6.5.1/solr-6.5.1.tgz
tar xzf solr-6.5.1.tgz solr-6.5.1/bin/install_solr_service.sh --strip-components=2
bash ./install_solr_service.sh solr-8.6.1.tgz

https://github.com/ckan/ckan/wiki/Install-and-use-Solr-6.5-with-CKAN#create-and-configure-the-ckan-core
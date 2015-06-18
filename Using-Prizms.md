### Prereqs

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

* `git@github.com:tetherless-world/logd.git`
* http://datahub.io/dataset/twc-logd

### Bootstrap

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

```
sudo apt-get update; sudo apt-get install curl
cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
```

### Review, Understand, and Set the Eight Configuration Parameters

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

```
opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user prizms --proj-home /data/home --repo git@github.com:tetherless-world/logd.git --upstream-ckan --our-base-uri http://logd.tw.rpi.edu --our-source-id tw-rpi-edu --our-datahub-id twc-logd
```
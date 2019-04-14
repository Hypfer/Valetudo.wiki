# Frequently asked questions

## Why does my robot speak Chinese?

Because it's language is set to Chinese!

Edit `/mnt/default/roborock.conf` and change `language=prc` to `language=en`.

## How do I install a different language sound pack?

The python-miio project offers a commandline tool to communitcate with the robot. This can upload a language pack and install the sound file in your preferred language.

1. Download the language pack

   [English](https://github.com/dgiese/dustcloud/raw/master/devices/xiaomi.vacuum/original-soundpackages/encrypted/english.pkg) | [German](https://files.haus-automatisierung.com/deutsch_aws.pkg)

2. Setup python-miio

   For this the following packages need to be installed:

   * python3
   * python3-pip
   * python3-venv

   Setup a python virtual env:

       mkdir miio
       cd miio
       python3 -m venv venv

   Install python-miio:

       source venv/bin/activate
       pip3 install wheel
       pip3 install python-miio

   Now you can install the sound pack with:

       mirobo --ip <ip> --token <token> install-sound /path/to/<lang>.pkg

## Where do I find the log file?

    tail -f /var/log/upstart/valetudo.log

## How to cleanup maps before Valetudo version 0.3.0?

First stop the watch daemon and then delete the files and start it again.

    stop rrwatchdoge
    rm -rf /mnt/data/rockrobo/rrlog/*
    start rrwatchdoge

## How can I get the token from the robots FileSystem?

`printf $(cat /mnt/data/miio/device.token) | xxd -p`
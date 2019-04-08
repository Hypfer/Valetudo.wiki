# Frequently asked questions

## Where do I find the log file?

    tail -f /var/log/upstart/valtudo.log

## How to cleanup maps before Valetudo version 0.3.0?

First stop the watch daemon and then delete the files and start it again.

    stop rrwatchdoge
    rm -rf /mnt/data/rockrobo/rrlog/*
    start rrwatchdoge
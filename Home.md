Disorganized notes on getting firegento-logger working with Magento, LogStash, Docker.

When you start a pblittle/docker-logstash container it runs https://github.com/pblittle/docker-logstash/blob/develop/1.4/base/bin/boot. If /opt/logstash/conf.d is empty or doesn't exist, that script creates it and downloads https://gist.githubusercontent.com/pblittle/1b7a2f02cd16fa1c58e9/raw/logstash_nxt.conf into it.

But we need a mildly more sophisticated logstash configuration.
Disorganized notes on getting firegento-logger working with Magento, LogStash, Docker.

When you start a pblittle/docker-logstash container it runs https://github.com/pblittle/docker-logstash/blob/develop/1.4/base/bin/boot. If /opt/logstash/conf.d is empty or doesn't exist, that script creates it and downloads https://gist.githubusercontent.com/pblittle/1b7a2f02cd16fa1c58e9/raw/logstash_nxt.conf into it.

But we need a mildly more sophisticated logstash configuration. Firegento's own wiki has a [sample configuration](https://github.com/firegento/firegento-logger/wiki/Logstash-Configuration). Next, I need a trivial way to send a test message. So I wrote a shell script to do that.

So far, I haven't successfully sent a message from Magento to LogStash. The best I've been able to do is generate a stacktrace when the TCP port 6666 is closed. So there is some evidence that firegento-logger, configured to use TCP and port 6666, is attempting to open a socket on port 6666.

I configured LogStash to take logs via TCP on port 6666 and connected to it using telnet. Lines I sent through telnet immediately appeared in Kibana, so I think that's working well. I just need to make firegento-logger try harder.

I've been able to send messages from Magento to Logstash on port 6666 now in TCP mode, but only with the "plain" codec. (That's actually the default codec – I didn't specify a codec.) But if I switch to the JSON codec, I don't see the messages getting through anymore.
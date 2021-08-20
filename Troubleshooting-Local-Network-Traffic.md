# Use rvictl to isolate dropped packets

The rvictl packet trace tool is native to tcpdump installation. If Terminal is unable to find the tool:

* Make sure you have the latest version of tcpdump installed.

* Make sure /usr/bin/ is in your shell search path.

If rvictl fails with the message: `bootstrap_look_up(): 1102`, run the following command to make sure the `com.tcpdump.rpmuxd` daemon is installed and loaded:

    sudo launchctl list com.tcpdump.rpmuxd

If the daemon is installed correctly, you will see the following output:

    $ sudo launchctl list com.tcpdump.rpmuxd

If the daemon isn’t installed correctly you’ll see the following:
````
   $ sudo launchctl list com.tcpdump.rpmuxd
     Could not find service "com.tcpdump.rpmuxd" in domain for system
````
This message can indicate that the daemon is unloaded. You can force it to load using the following command:

    sudo launchctl load -w /System/Library/LaunchDaemons/com.tcpdump.rpmuxd.plist

# Debugging Local Network Traffic

Avoid dropped packets by increasing tcpdump's recording buffer size. If you record all the bytes of each packet, you may encounter an overrun in the kernel packet recording buffer. In this case, rvictl will report a problem. Print a summary of packets recording, filtering, and drops by running:

````
$ sudo tcpdump -i en0 -w trace.pcap
`````
You'll see output similar to the following:

````
tcpdump: listening on en0, link-type EN10MB (Ethernet), capture size 65535 bytes
^C
94 packets captured
177 packets received by filter
0 packets dropped by kernel
````
If the dropped count is non-zero, increase the packet recording buffer size by passing the -t option to tcpdump:

````
tcpdump -i eth2 -t

listening on eth2, link-type EN10MB (Ethernet), capture size 65535 bytes
STP 802.1d, Config, Flags [none], bridge-id 8000.52:54:00:e1:1c:10.8003, length 43
STP 802.1d, Config, Flags [none], bridge-id 8000.52:54:00:e1:1c:10.8003, length 43
````

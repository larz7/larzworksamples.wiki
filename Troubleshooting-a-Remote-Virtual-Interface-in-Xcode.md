# Troubleshooting a Remote Virtual Interface (RVI) in Xcode

The rvictl tool is native to Xcode installation. If Terminal is unable to find the tool:

* Make sure you have the latest version of Xcode installed.

* Make sure /usr/bin/ is in your shell search path.

If rvictl fails with the message: `bootstrap_look_up(): 1102`, run the following command to make sure the com.apple.rpmuxd daemon is installed and loaded:

`sudo launchctl list com.apple.rpmuxd`

If the daemon is installed correctly, you will see the following output:

`$ sudo launchctl list com.apple.rpmuxd`
`{`
    `"Label" = "com.apple.rpmuxd";`
    `…`
`};`

If the daemon isn’t installed correctly you’ll see the following:

$ sudo launchctl list com.apple.rpmuxd
Could not find service "com.apple.rpmuxd" in domain for system
This message can indicate that the daemon is unloaded. You can force it to load as follows:

sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.rpmuxd.plist
Understand How Your Network Debugging Tool Deals with Local Traffic
Some network debugging tools have problems dealing with traffic to or from the local machine, and some work best with that arrangement. Consult the documentation that comes with your tool for up-to-date information about its limitations.

For example, the tcpdump tool may flag the TCP checksum of packets sent by the local machine as bad. This is because of TCP checksum offloading. It’s not a fatal problem, but if the bad checksums bother you, turn off this check by passing the -K option to tcpdump.

Avoid Dropped Packets by Increasing the Recording Buffer Size
If you record all the bytes of each packet, it’s possible to overrun the kernel’s packet recording buffer. In this case, your packet trace tool should report a problem. For example, the tcpdump tool prints a summary of how many packets were recorded, filtered, and dropped when you stop the recording.

$ sudo tcpdump -i en0 -w trace.pcap
tcpdump: listening on en0, link-type EN10MB (Ethernet), capture size 65535 bytes
^C
94 packets captured
177 packets received by filter
0 packets dropped by kernel
If the dropped count is non-zero, increase the packet recording buffer size by passing the -B option to tcpdump.

Note

For more information about this and other tcpdump options, see Reading UNIX Manual Pages.
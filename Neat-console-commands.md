# Network
* For nics that support it, blink the port:
   ```
   # ethtool --identify <iface>
   ```
* Link iface name to pci id:
   ```
   # lshw -c network -businfo
   ```
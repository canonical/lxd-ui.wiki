1. Create 3 VMs with latest ubuntu
2. In each of the VMs run

        snap refresh lxd --channel=latest/edge
        snap install microcloud lxd microceph microovn

3. When step 2. finished on all three VMs, initialize microcloud on the first VM. Accept defaults, select the other two nodes when asked.

        microcloud init

4. Connect lxd ui to the ip of the first VM
5. Create a network of type "bridge" with name "lxcbr0" via the UI.
6. Edit the lxcbr0 and set "dhcp ranges" and "ovn ranges" under the "ipv4" section. Adjust IPs to the range the network got auto assigned on creation.
 - dhcp ranges: 10.189.182.1-10.189.182.127
 - ovn ranges: 10.189.182.128-10.189.182.200
7. You can now create and edit OVN networks with lxcbr0 as uplink

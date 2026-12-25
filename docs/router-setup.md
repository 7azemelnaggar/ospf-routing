# Router and PC Setup

Needed once after cloning. The GNS3 project already keeps each router's `/etc/frr` directory persistent, so the configuration survives restarts once it is saved.

## Consoles

- Use **right-click → Auxiliary console** to get a `/ #` shell on a router.
- Double-clicking opens the main console, which is attached to FRR's watchdog. **Never press Ctrl+C there**: it stops the router.
- Don't run `/usr/lib/frr/frrinit.sh restart`. It stops FRR's main process, and the container with it.

## Routers

Repeat for R1–R9, in the Auxiliary console.

1. Enable OSPF at boot, and start it now:
   ```sh
   sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
   pgrep ospfd >/dev/null || /usr/lib/frr/ospfd -d -F traditional -A 127.0.0.1
   ```
2. Run `vtysh`, paste the router's file from [`configs/routers/`](../configs/routers), then type `exit`.

   Messages such as `Can't open .../vtysh.conf` or `Can't open ospfd.conf.XXXXXX` are expected. The interface addresses are saved in `zebra.conf`; the next step saves the OSPF part.
3. Save the OSPF configuration from the `/ #` shell:
   ```sh
   vtysh -c 'show running-config ospfd' 2>/dev/null | sed -n '/^frr version/,$p' > /etc/frr/ospfd.conf
   chown frr:frr /etc/frr/ospfd.conf; chmod 600 /etc/frr/ospfd.conf
   ```

After any later change, run `vtysh -c 'write memory'` and repeat step 3. Never save while a link is shut down for a test.

## PCs

Double-click each PC and paste its file from [`configs/pcs/`](../configs/pcs).

## Cabling

| Router | eth0 | eth1 | eth2 | eth3 | eth4 |
|---|---|---|---|---|---|
| R1 | R4 | R2 | R3 | LAN1 | |
| R2 | R1 | LAN2 | R3 | | |
| R3 | R1 | LAN3 | R2 | | |
| R4 | R1 | R7 | R5 | R6 | LAN4 |
| R5 | R4 | LAN5 | R6 | | |
| R6 | R4 | LAN6 | R5 | | |
| R7 | R4 | R8 | R9 | LAN7 | |
| R8 | R7 | LAN8 | R9 | | |
| R9 | R7 | LAN9 | R8 | | |

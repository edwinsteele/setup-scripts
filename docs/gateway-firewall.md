# Gateway firewall and Tailscale

## Deploying a PF change

Confirm a fresh SSH login to `192.168.20.254` from the LAN before applying the
gateway rules. Use the LAN inventory entry and limit the run to the PF role.

```sh
cd ansible
ansible-playbook -u root -i inventory.yml site.yml --tags pf --limit 192.168.20.254
```

The role checks the rendered candidate with `pfctl -n` before installing it.
After a reload, inspect `doas pfctl -sr`, confirm the absence of a WAN SSH
allow rule, and verify a fresh LAN SSH login. Keep the working admin session
open through the checks. A rule reload can leave existing states active.

The WAN SSH closure was deployed over the LAN on 2 December 2026. A
fresh LAN SSH login succeeded and the active rules showed the WAN SSH
allow rule had been removed.

## Diagnosing relayed connections

On 2 December 2026, two Mac Studio tests reported
`MappingVariesByDestIP: true`. Simultaneous LAN and WAN captures showed PF
assigning different WAN source ports to requests from each Studio UDP
socket. In a separate test from the gateway's WAN address, each of two UDP
sockets had one consistent public IP and port across six STUN destinations.
The ISP translated the ports consistently across that sample of
destinations.

Later that day, a trial scoped to IPv4 UDP from the Studio's reserved
LAN address preserved both source ports across all 68 destinations
matched in each LAN and WAN capture. With 93 STUN servers, each baseline
socket received 77–79 distinct public mappings. With `static-port`,
each of five sockets received one to four public mappings, with 90–93
servers agreeing on the same mapping. Two of three `tailscale netcheck`
runs still reported `MappingVariesByDestIP: true`. After rollback the
baseline mapping behavior returned, and a fresh LAN SSH session verified
the post-closure rules.

In the MacBook Air 5G trial, all 20 Air-to-Studio baseline pings used
Sydney DERP, with a median round trip of 54 ms. With the temporary rule
active, the Air still reached the Studio only via DERP, and all 15
Studio-to-Air pings used Sydney DERP. PF counters showed the trial rule
was handling Studio UDP traffic. The trial was rolled back and a fresh
LAN SSH login verified the WAN SSH closure was still active.

Viking also uses the OpenBSD gateway on the same LAN. Its baseline
`tailscale netcheck` showed working outbound UDP, no native IPv6, and
`MappingVariesByDestIP: true`. Measure the Air-to-Viking and
Air-to-Studio paths separately in any IPv6 pilot.

The Mac Studio uses IPv4 through PF and ISP CGNAT. To isolate the two NAT
layers, capture IPv4 STUN requests on the gateway's LAN and WAN interfaces
in two terminals. Get the Studio's current Ethernet IPv4 address with
`ipconfig getifaddr en0` before filtering by it.

```sh
doas tcpdump -ni igc1 'ip and udp and src host <studio-lan-ip> and dst port 3478'
doas tcpdump -ni igc0 'ip and udp and dst port 3478'
```

Run `tailscale netcheck` on the Studio. Pair the LAN and WAN packets by
destination and timing. Compare requests that use a single LAN source port
and go to different STUN destinations.

- If the WAN source port varies by destination, PF contributes to the
  problem. Reserve an address for the Studio outside the DHCP pool and
  confirm the client UDP source port before testing a scoped `static-port`
  rule. Use mutually exclusive match conditions for that rule and the
  general NAT rule.
- If the WAN source port stays consistent and `netcheck` still reports
  `MappingVariesByDestIP: true`, the variation occurs upstream. Check for
  native IPv6 prefix delegation or a CGNAT opt-out with the ISP. A reachable
  Tailscale peer relay is another option if the link stays relayed.

After any NAT change, repeat the checks with fresh UDP states and use
`tailscale ping <studio-tailnet-name>` from the Air on 5G. Judge the result
by the final direct or relayed path and by Screen Sharing responsiveness.
Keep the PF state table and the Studio's Tailscale session active while they
provide remote access.

## Native IPv6

On 2 December 2026, the OpenBSD 7.8 gateway had WAN autoconfiguration
enabled, an IPv6 link-local WAN address, no IPv6 default route, and IPv6
forwarding disabled. PF logged blocked inbound router advertisements on
`igc0` with the managed-address flag set.

A gateway-only DHCPv6 test that day requested a /64 and received a /60,
enough for sixteen /64 networks. A follow-up run with a fresh DHCPv6
client identity did not obtain another lease. The original prefix still
routed. Using a temporary address from that prefix on `igc0`, the gateway
received ICMPv6 replies and completed TCP connections on port 443 to
both Cloudflare and Google. The probes used two host routes through the
ISP's link-local router. IPv6 forwarding and LAN router advertisements
were off throughout. The temporary rules, address, routes and local lease
files were removed. A fresh LAN SSH login verified the pre-test gateway
configuration.

Verify consistent lease acquisition and renewal ahead of enabling IPv6
forwarding or LAN router advertisements. Keep PF default-deny for
unsolicited WAN traffic, scope IPv4 NAT to `inet`, and verify the rules
required for DHCPv6, router and neighbor discovery, and ICMPv6 errors
such as Packet Too Big. Test WAN filtering and LAN connectivity before
relying on IPv6 for Tailscale.

## Keeping the LAN on IPv4

Edwin confirmed on 2 December 2026 that a dynamic public IPv4 address is
unavailable. Read-only PCP ANNOUNCE and NAT-PMP queries got no reply
from the ISP's IPv4 next hop.

### Next test for Viking

After the OpenBSD upgrade, get approval for a time-limited Viking-only
trial. Keep native IPv6 on the gateway's WAN, the LAN on IPv4, and
Tailscale on the existing hosts.

1. Re-establish WAN IPv6 and verify the gateway can renew the delegated
   prefix using a stable DHCPv6 client identity.
2. Temporarily allow and translate one WAN IPv6 UDP endpoint to
   Viking's IPv4 Tailscale listener using PF `af-to inet`. OpenBSD 7.8
   accepted the rule in a syntax-only check with documentation
   addresses. Viking's Tailscale 1.104.1 supports advertising the
   endpoint via `staticEndpoints`.
3. Capture packets in both directions on the WAN and LAN. From the Air
   on Telstra 5G, run `tailscale ping --c=20 100.118.207.69` and
   look for `via [IPv6]:port`. After the test, restore the pre-trial
   gateway and Viking configuration and verify fresh LAN SSH access.

Confirm support for arbitrary endpoints in the Studio's macOS app
before planning a direct trial there.

A second candidate is a Tailscale Peer Relay on Viking with a translated
public IPv6 UDP endpoint and a LAN IPv4 endpoint. Test that both the
Air-to-Viking and Air-to-Studio paths report `peer-relay` before relying
on it. An externally hosted Peer Relay is also an option with a public
UDP endpoint.

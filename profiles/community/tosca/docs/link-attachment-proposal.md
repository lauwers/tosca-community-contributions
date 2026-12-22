# What a Link Between a Platform and a Network Carries

*Drafted with an AI assistant (Claude); reviewed and submitted by Chris Lauwers.*

**Status:** Proposal — for discussion.
**Audience:** TOSCA Community.
**Purpose:** Give the abstract `LinksTo` relationship typed properties for a platform's
attachment to a network, the interface that attaches it and the addresses that interface holds,
so that every realization reads them under one name and a processor can check them.

**Related documents:** [abstract base profile](../abstract/base/profile.yaml) — `Platform`,
`Network`, `LinksTo` · [core profile](../core/profile.yaml) — `IPv4` and the other address types ·
[modeling-methodology](modeling-methodology.md)

---

## Where the question arises

A `Platform` attaches to each network it is on through its `links-to` requirement, a `LinksTo`
relationship to the network's `Linkable` capability. `LinksTo` declares one property,
`implementation-details`, an opaque YAML string.

Some facts belong to the attachment itself rather than to either end. A platform with two
interfaces, one on a management network and one on a control network, has a different address
and a different interface on each; a network has many platforms on it, each with its own. So
neither the platform's properties nor the network's can hold them:

- **Which interface attaches the platform.** Interface order and operating-system interface names
  are not stable across devices or reboots, so an interface is identified by its permanent
  hardware address. This is an engineered assignment for a device that is cabled before it is
  provisioned: the realization finds the interface on the device by it.
- **The addresses the interface holds on the network.** Supplied where addressing is engineered,
  as it is on plant and data-center networks with static assignments; assigned by the network
  where it runs DHCP or a cloud allocates them.

Today a realization that needs either has only `implementation-details` to read them from, and
each one invents its own names inside it. A processor cannot validate a value it does not know
the meaning of, a discovery step that reads the interfaces of a device has no property to
populate, and two realizations of the same platform type cannot be exchanged without rewriting
the inputs that feed them.

## The proposal

**`LinksTo` carries the attachment as two typed properties.**

```yaml
relationship_types:
  LinksTo:
    derived_from: DependsOn
    properties:
      mac-address:
        description: >-
          The permanent hardware address of the platform's interface on the network, which
          identifies the interface on the platform. Supplied where the interface exists before
          the platform is provisioned and must be found; left unset where the realization
          creates the interface.
        type: MacAddress
        required: false
      addresses:
        description: >-
          The addresses the platform's interface holds on the network. Supplied where the
          addressing is engineered; where the network assigns them, the realization populates
          the attribute of the same name with the addresses assigned.
        type: list
        entry_schema: IPAddress
        required: false
      implementation-details:
        type: YAML
        required: false
    valid_capability_types: [Linkable]
```

1. **`mac-address` identifies the interface.** It is the interface's permanent address, the one
   its hardware reports, not one an operating system may set. A realization resolves the
   interface's name on the device from it.
2. **`addresses` is what the interface holds on the network.** A list, since an interface may
   hold several, an IPv4 and an IPv6 address among them. As for every property, the attribute of
   the same name is the runtime value: the property states the engineered assignment, and the
   realization reports what the interface actually holds, which is where an address the network
   assigns is read.
3. **`implementation-details` stays,** for what one technology's realization needs and the
   abstract types do not model.
4. **Two data types in `core`:**
   - `MacAddress`, a string of six two-digit hexadecimal octets separated by colons
     (`00:0c:29:0b:cc:1a`), the form Redfish and most operating systems report.
   - `IPAddress`, a string holding an IPv4 address or an IPv6 address, the latter checked for
     its characters only, as `SshUrl` checks an IPv6 host. `IPv4` stays for a value that must
     be IPv4.

## What follows

- **One vocabulary for every platform.** The properties are on the abstract relationship, so
  they hold for every type derived from `Platform` and every type derived from `Network`, and a
  realization of any of them reads them under the same names.
- **Discovery has a place to write.** DMTF Redfish models a system's interfaces as
  `EthernetInterface` resources: `PermanentMACAddress` is `mac-address`, and the `Address` of each
  entry of `IPv4Addresses` and `IPv6Addresses` is an entry of `addresses`. A collect operation
  that walks a device's interfaces can report them against the link whose network the
  interface is on, and a processor can compare what it found with what was engineered.
- **What stays on the ends.** The platform's `mgmt-address` is how the orchestrator reaches the
  platform, which is a property of the platform, though it usually names one of the addresses of
  one of its links. A network's address range, gateway and VLAN are the network's, shared by
  every link to it.
- **A realization reads them through its property mappings.** A realization of a `Platform`
  maps `links-to` onto a requirement of an interface node of its own, and a property mapping,
  whose key is a path from the substituted node, carries each link's values into an input:

  ```yaml
  substitution_mappings:
    properties:
      [RELATIONSHIP, links-to, ALL, mac-address]: interface_macs
    requirements:
      - [links-to, UNBOUNDED]: [interface, $relationship_index, link]
  ```

  The interface node counted from that input reads entry `$node_index` of it, which is the link
  its own `link` requirement is mapped from.
- **Validation a processor may add.** With the address typed and the network's `cidr-block`
  known, a processor can check that every address of a link is within the range of the network
  it links to. TOSCA has no built-in function that tests whether an address is in a range, so
  the check is the processor's or a realization's for now.

## Questions for the discussion

1. **One address or a list.** A list covers dual-stack interfaces and secondary addresses at the
   cost of an index in every expression that reads the common single address.
2. **The prefix length.** An address is stated without its prefix length here, since the
   network's `cidr-block` carries it. An attachment to a network that does not state a range
   would need it on the link instead.

## Evidence

In one orchestrator's realizations of compute platforms, five realizations carry this pair
today, each in `implementation-details` under names of its own: an address on one network, or a
list of address and hardware-address pairs parallel to the platform's links. Each decodes the
YAML, and none of the values is checked before a realization runs.

## Decision sought

Add `mac-address` and `addresses` to `LinksTo` in `community.tosca.abstract.base`, and
`MacAddress` and `IPAddress` to `community.tosca.core`, with the meaning stated in (1) to (4).

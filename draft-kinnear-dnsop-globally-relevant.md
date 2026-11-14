---
title: "Globally Relevant HTTPS RRs"
abbrev: "Globally Relevant HTTPS RRs"
category: std

docname: draft-kinnear-dnsop-globally-relevant-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
keyword:
 - DNS
 - SVCB
 - HTTPS
 - SvcParamKey
 - globally-relevant
venue:
  github: "ekinnear/draft-kinnear-globally-relevant"
  latest: "https://ekinnear.github.io/draft-kinnear-globally-relevant/draft-kinnear-dnsop-globally-relevant.html"

author:
 -
    fullname: "Eric Kinnear"
    organization: Apple Inc.
    email: "ekinnear@apple.com"
 -
    fullname: "Nidhi Jaju"
    organization: Google
    email: "nidhijaju@google.com"
 -
    fullname: "Ian Swett"
    organization: Google
    email: "ianswett@google.com"

--- abstract

DNS answers for SVCB and HTTPS resource records are typically treated as
scoped to the network on which they were obtained. This requires clients to
re-resolve DNS when changing network attachments, adding latency to connection
establishment. This document defines a new SvcParamKey, "globally-relevant",
for use in SVCB and HTTPS DNS resource records as defined in {{!RFC9460}}. When
present, this boolean flag indicates that the service binding parameters in
the record are valid regardless of the client's network attachment point.
Clients that observe this flag can reuse cached SVCB and HTTPS records across
network changes, subject to normal TTL expiry.


--- middle

# Introduction

When a client changes its network attachment, for example, by switching from one
Wi-Fi network to another, transitioning between Wi-Fi and cellular
connectivity, or connecting or disconnecting a VPN, current practice requires
it to re-resolve DNS records for connections on the new network attachment.
This is because DNS answers may be network-specific due to split-horizon DNS
deployments, geographic load balancing, or network-level content policies. The
re-resolution adds latency to connection establishment after every network
transition, delaying the user experience.

Many widely-used services, however, serve DNS answers that are identical
regardless of which network the query traverses. Their HTTPS and SVCB resource
records, including ALPN protocol identifiers, Encrypted ClientHello
(ECH) configurations, port numbers, and address hints, are globally consistent.
For these services, re-resolving DNS after a network change is unnecessary
overhead that delays connection establishment without providing any benefit.

This document defines a new SvcParamKey called "globally-relevant" for SVCB
and HTTPS resource records {{RFC9460}}. It is a boolean flag with an empty
value that authoritative DNS servers set to indicate the record's service
binding parameters are valid regardless of network context. Clients observing
this flag MAY continue using cached SVCB and HTTPS records after network
transitions, avoiding the latency of re-resolution.

This mechanism is strictly opt-in. Services that do not include the
"globally-relevant" SvcParamKey continue with current behavior, and their
records are treated as network-scoped as they are today.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

The following terms are used in this document:

Network attachment change:
: A change in the client's network connectivity, such as switching from one
Wi-Fi network to another, transitioning between Wi-Fi and cellular
connectivity, or connecting or disconnecting a VPN.

Authoritative server:
: A DNS server that is authoritative for a zone and generates responses
for names in that zone, as defined in {{?RFC9499}}.

Recursive resolver:
: A DNS resolver that resolves queries on behalf of a client by
iteratively querying authoritative servers, as defined in {{?RFC9499}}.

Origin server:
: The server that terminates the client's transport connection to the
service identified by an SVCB or HTTPS resource record. For HTTP-based
services, this is the origin server as defined in
{{Section 3.6 of ?RFC9110}}. The `ipv4hint` and `ipv6hint` parameters of
an SVCB or HTTPS record are hints for reaching this server.

Operator:
: In this document, an entity that runs both the authoritative server for
a service's zone and the origin server for that service. Where a single
operator holds both roles, it can correlate observations between DNS
queries and connections.


# The "globally-relevant" SvcParamKey

The "globally-relevant" SvcParamKey is a boolean flag parameter for SVCB and
HTTPS resource records {{RFC9460}}. Its presence indicates that the
authoritative DNS server asserts the service binding parameters in this record
are valid regardless of the client's network attachment point.

## Wire Format

The SvcParamKey number is TBD. The value MUST be empty (length 0), following the
same pattern as "no-default-alpn" (SvcParamKey 2) defined in Section 7.1.2 of
{{RFC9460}}. If a client receives this SvcParamKey with a non-empty value, the
client MUST ignore the parameter.

## Presentation Format

In DNS zone file presentation format, the key is represented as simply
`globally-relevant` with no value. For example:

~~~ dns-rr
example.com. 300 IN HTTPS 1 . alpn=h2,h3 globally-relevant
~~~

## Applicability

This parameter is applicable to both SVCB (RR type 64) and HTTPS (RR type 65)
resource records. It is only meaningful in ServiceMode records (those with
SvcPriority greater than 0) that carry service binding parameters. It has no
meaning in AliasMode records.


# Client Behavior

When a client receives an SVCB or HTTPS record containing the
"globally-relevant" SvcParamKey, it MAY retain the cached record and continue
using its service parameters after a network attachment change.

A client MUST NOT reuse a record across a network attachment change unless the
record is held in a cache that meets the requirements of {{identity-scope}}.

The record's TTL still applies. The "globally-relevant" flag does not extend the
record's cache lifetime; it only permits reuse of the cached record across
network changes within the remaining TTL window.

If a client experiences connection failures when using cached parameters after a
network change, it SHOULD re-resolve the record regardless of the
"globally-relevant" flag.

Clients MAY choose to ignore the "globally-relevant" flag entirely and always
re-resolve on network changes. This flag is purely permissive and does not
mandate any specific client behavior.

When address hints (`ipv4hint`, `ipv6hint`) are present in a record carrying
the "globally-relevant" flag, the globally-relevant assertion covers those
hints as well. Clients MAY use the cached address hints on the new network,
though they SHOULD prefer fresh address resolution if readily available and MAY
choose to re-resolve in parallel with connection attempts to the cached address
hints.

## Address Synthesis Across Networks

On IPv6-only networks that provide NAT64 connectivity {{?RFC6146}}, clients can
synthesize IPv6 addresses from IPv4 addresses using the network's NAT64 prefix,
discovered via Router Advertisements {{?RFC8781}} or DNS-based mechanisms
{{?RFC7050}}. The "globally-relevant" flag asserts that the addresses in
`ipv4hint` and `ipv6hint` are globally valid as published by the authoritative
server; it does not assert the validity of any locally-synthesized addresses
derived from those hints.

If a client has synthesized an IPv6 address from an `ipv4hint` value using one
network's NAT64 prefix, it MUST NOT reuse that synthesized address after moving
to a different network. Instead, the client MUST re-synthesize using the NAT64
prefix of the new network, if available. The original `ipv4hint` value itself
remains valid and can be used as input to the new synthesis.

# Server Behavior

An authoritative DNS server SHOULD set the "globally-relevant" SvcParamKey
only when the service binding parameters in the record are consistent across
all resolvers and network paths. This typically applies to globally-deployed
services with uniform configurations.

Services that employ split-horizon DNS, geo-dependent load balancing, or
network-specific configurations MUST NOT set this flag. The flag asserts that
all parameters in the record, including ALPN values, ECH configurations, and
port numbers, are globally valid. If any parameter varies by network context,
the flag MUST NOT be set.

In particular, if the record includes `ipv4hint` or `ipv6hint` parameters,
the addresses contained in those hints MUST be reachable and correct on all
networks, not just the network on which the record was originally resolved.
Servers that use address hints to direct clients to network-specific
endpoints (e.g., CDN edge nodes selected by resolver location) MUST NOT set
the "globally-relevant" flag unless those address hints are valid globally.

Operators are strongly suggested to carefully audit their DNS configurations
before deploying the "globally-relevant" flag, as incorrect use could cause
clients to use inappropriate service parameters after network changes.

# Resolver Behavior

Recursive resolvers MUST pass the "globally-relevant" SvcParamKey through
to clients transparently, without modification.

Resolvers MUST NOT add or remove the "globally-relevant" flag. The assertion
of global relevance is made by the authoritative server for the zone, and
resolvers are not in a position to make or override this determination.

Some resolvers modify DNS responses for operational purposes, such as DNS64
synthesis {{?RFC6147}} or content filtering. When a resolver synthesizes or
rewrites a response, it is effectively acting as the authoritative source for
that modified answer. Such synthesized answers SHOULD NOT carry
the "globally-relevant" flag, as the resolver cannot assert that its
locally-modified response is valid on other networks.


# Security Considerations

## Incorrect Use {#incorrect-use}

If an authoritative server incorrectly sets the "globally-relevant" flag on a
record whose parameters vary by network, clients may use inappropriate service
configurations after a network change. This could manifest as connection
failures or as connections to unintended endpoints if address hints are
incorrect for the client's new network. Operators bear responsibility for
ensuring the flag is only set on records with truly globally-consistent
parameters.

Clients MUST NOT reuse cached address hints across network changes for
connections that are not authenticated by a security protocol, such as TLS.
This allows clients to reject connections established to an address that
responds to incoming packets, but no longer represents the desired host.


## Network Filtering

Some networks apply DNS-based content filtering or access control policies.
The "globally-relevant" flag allows clients to skip DNS re-resolution when
joining such networks, which means the network's filtered DNS responses would
not be applied to cached records. However, this does not meaningfully weaken
network-level controls: users can already bypass DNS-level filtering by using
alternative resolvers, encrypted DNS, or connecting directly to known IP
addresses in some cases. Networks that require effective traffic control
already need to enforce policies at layers beyond DNS, such as IP-level or
SNI-based firewalling. The "globally-relevant" flag does not change this.

A client that refreshes a globally relevant record in the background on a new
network, for example before its TTL expires, can find that the new network
blocks or refuses the resolution. In that case, the client SHOULD stop using
the cached record rather than continuing to connect to the cached endpoints.
A failed refresh on a network that otherwise resolves DNS indicates that the
cached parameters might not be appropriate for that network, regardless of
the flag.


## DNSSEC Considerations

Where DNSSEC validation is employed, the "globally-relevant" flag does not
change validation requirements. Cached records that were validated remain
usable as long as the DNSSEC signatures have not expired. Clients performing
DNSSEC validation MUST NOT reuse a cached record if the DNSSEC signature has
expired, even if the record's TTL has not.


## Downgrade and Upgrade Attacks

An on-path attacker that can modify DNS responses could strip the
"globally-relevant" flag from records, causing clients to re-resolve
unnecessarily after network changes. This degrades performance to current
behavior but does not otherwise affect security.

An on-path attacker could also add the "globally-relevant" flag to a record that
the authoritative server did not mark as globally relevant. The impact of this
is limited: the client may reuse a record that would otherwise have been
re-resolved, which is only problematic if the record was network-specific, and
the resulting connection will fail to authenticate the host. DNSSEC also
protects against both of these modification attacks, when deployed.


# Privacy Considerations

## Cross-Network Linkability {#linkability}

When a client re-resolves an SVCB or HTTPS record after a network change, the
zone operator has an opportunity to return a different answer, and values
selected for the previous resolution are discarded. When a client reuses a
record across networks, any value that the operator selected for that client
is presented again from the new network. An operator that wishes to track a
client across networks can therefore encode an identifier in any part of the
record that influences the client's subsequent behavior in a way the operator
can observe. Examples include:

* a per-client address in `ipv4hint` or `ipv6hint`, observed when the client
  connects to that address;

* a per-client ServiceMode TargetName, observed when the client resolves that
  name or connects to the address it resolves to;

* a per-client ECH configuration ({{?I-D.ietf-tls-svcb-ech}}), whose
  configuration identifier and public key are observed by the client-facing
  server;

* a per-client `port` value, observed when the client connects to that port;
  and

* a per-client sequence of SvcPriority values across several ServiceMode
  records, observed through the order in which the client attempts the
  corresponding endpoints, for example when the operator's servers reject
  connections with a TCP RST to cause the client to try the next endpoint.

This list is not exhaustive. Any SvcParam whose value affects client behavior
that the operator can observe can carry an identifier.

This linkage is of the same kind as that provided by other state that clients
retain across network changes, such as HTTP cookies {{?RFC6265}} and TLS
session tickets {{?RFC8446}}. Alternative Services {{?RFC7838}} address the
same concern for the "persist" parameter by having clients clear cached
alternative services along with other origin-specific state (see
{{Section 9.4 of RFC7838}}). This document takes the same approach.

## Identity-Scoped Caching {#identity-scope}

Any cache that honors the "globally-relevant" flag MUST be scoped to the
client's identity state, and MUST be cleared whenever that identity state is
cleared. A cache that cannot be scoped in this way MUST ignore the flag.

In this document, a client's identity state is the state that allows an
origin to recognize the client across connections, such as HTTP cookies, TLS
session tickets, and cached HTTP responses. Many clients maintain several
such scopes, for example per user profile, per private browsing session, or
per top-level site. A record cached under one identity scope MUST NOT be
reused under another.

These requirements apply to the cache, regardless of which component
implements it. For example, a system stub resolver that is shared by many
applications typically has no knowledge of those applications' identity
state. Such a resolver ignores the flag and continues to partition its cache
by network attachment, unless its interface allows applications to identify
the identity scope that a query belongs to, or to clear cached records when
they clear their own identity state.

With an identity-scoped cache, an operator that encodes an identifier in a
globally relevant record learns no more than it could already learn from
other state retained within that identity scope.

## Identifier Leakage {#leakage}

A client might accept being recognized by a service, for example while it is
signed in, while still expecting that third parties cannot link its activity
across networks. If a record carrying the "globally-relevant" flag contains
values that differ between clients, an on-path observer that sees the client's
connections on more than one network, or several observers that share their
observations, can use those values to link the client's activity across those
networks. This leakage can occur without any intent to track. For example, a
load balancer that returns a randomly selected address or TargetName in each
response gives each client a value that is likely to be distinct, and that
value would be carried to every network on which the client reuses the record.

To avoid such leakage, zone operators SHOULD set the "globally-relevant" flag
only on records whose contents are identical for all clients. Zone operators
SHOULD NOT set the flag on records whose contents are selected per query or
per client, including by random selection among endpoints. A zone operator
that load balances across several endpoints can instead publish all of them
in every response. Deployments that serve the same record to all clients,
such as services reached via anycast addresses, are best suited to the
"globally-relevant" flag.


# IANA Considerations

This document requests IANA to register the following entry in the "Service
Parameter Keys (SvcParamKeys)" registry {{RFC9460}}:

| Number | Name              | Meaning                                   | Change Controller  | Reference      |
|--------|-------------------|-------------------------------------------|--------------------|----------------|
| TBD    | globally-relevant | Record is valid across network changes    | IETF               | (this document)|


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.

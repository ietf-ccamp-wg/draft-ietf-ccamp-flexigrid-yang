---
title: "A YANG Data Model for Flexi-Grid Optical Networks"
abbrev: "Flexi-Grid YANG"
category: std

docname: draft-ietf-ccamp-flexigrid-yang-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Routing"
workgroup: "CCAMP Working Group"
keyword:
 - flexi-grid
 - DWDM
 - optical network
 - TE topology
 - YANG
venue:
  group: "Common Control and Measurement Plane"
  type: "Working Group"
  mail: "ccamp@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/ccamp/"
  github: "ietf-ccamp-wg/draft-ietf-ccamp-flexigrid-yang"
  latest: "https://ietf-ccamp-wg.github.io/draft-ietf-ccamp-flexigrid-yang/draft-ietf-ccamp-flexigrid-yang.html"

author:
  -
    ins: J.E. Lopez de Vergara
    name: Jorge E. Lopez de Vergara Mendez
    org: Naudit HPCN
    email: jorge.lopez_vergara@uam.es
  -
    ins: D. Perdices Burrero
    name: Daniel Perdices Burrero
    org: Universidad Autonoma de Madrid
    email: daniel.perdices@uam.es
  -
    name: Daniel King
    org: Old Dog Consulting
    email: daniel@olddog.co.uk
  -
    name: Young Lee
    org: Samsung
    email: younglee.tx@gmail.com
  -
    name: Haomian Zheng
    org: Huawei Technologies
    email: zhenghaomian@huawei.com

contributor:
  -
    name: Oscar Gonzalez de Dios
    ins: O. Gonzalez de Dios
    org: Telefonica
    email: oscar.gonzalezdedios@telefonica.com
  -
    name: Gabriele Galimberti
    email: ggalimbe56@gmail.com
  -
    name: Sergio Belotti
    org: Nokia
    email: sergio.belotti@nokia.com
  -
    name: Zafar Ali
    org: Cisco
    email: zali@cisco.com
  -
    name: Daniel Michaud Vallinoto
    org: Universidad Autonoma de Madrid
    email: daniel.michaud@estudiante.uam.es
  -
    name: Steven Hill
    org: MTN Group Technology
    email: Steven.Hill@mtn.com
  -
    name: Victor Lopez
    org: Nokia
    email: victor.lopez@nokia.com
  -
    name: Italo Busi
    org: Huawei Technologies
    email: italo.busi@huawei.com
  -
    name: Aihua Guo
    org: Futurewei
    email: aihuaguo.ietf@gmail.com

normative:
  ITU-T_G.694.1:
    title: "Spectral grids for WDM applications: DWDM frequency grid"
    author:
      org: ITU-T Recommendation G.694.1
    date: October 2020
    seriesinfo: ITU-T G.694.1
  ITU-T_G.872:
    title: Architecture of optical transport networks
    author:
      org: International Telecommunication Union
    date: January 2021
    seriesinfo: ITU-T G.872 Amendment 1

--- abstract

This document defines a YANG module for managing flexi-grid optical
networks.  The model defined in this document describes the
traffic engineering topology of a flexi-grid network.  It is based on and augments existing YANG
models that describe network and traffic engineering topologies.

--- middle

# Introduction

The flexible grid (flexi-grid) optical network technology defined by
the International Telecommunication Union Telecommunication
Standardization Sector (ITU-T) and documented in Recommendation ITU-
T_G.694.1 {{ITU-T_G.694.1}} and ITU-T_G.872 {{ITU-T_G.872}} provides an
enhanced Dense Wavelength Division Multiplexing (DWDM) grid by
defining a set of nominal central frequencies, slot widths, and the
concept of the "frequency slot".  This technology increases both
transport network scalability and flexibility, allowing the
optimization of bandwidth usage.

{{?RFC7698}} provides a framework for GMPLS-Based control of flexi-grid
DWDM networks while {{!RFC7699}} defines generalized labels for the use
of GMPLS in flexi-grid networks.

{{?RFC8363}} provides extensions to the OSPF-TE protocol so as to
support GMPLS control of flexi-grid networks.

This document presents a YANG data model {{!RFC7950}} for flexi-grid
objects in the dynamic optical network, including nodes, transponders
and links, as well as how such links interconnect nodes.  This model
is independent of control plane protocols.

This document identifies the flexi-grid components, parameters, and
their values.  It characterizes the features and the performances of
the flexi-grid elements.  For this, it augments the
"ietf-te-topology" module {{!RFC8795}} and uses the Layer 0 types and
groupings defined in {{!I-D.ietf-ccamp-rfc9093-bis}}.

An application example in {{example}} is also provided to better
understand the utility of this YANG model.

A companion document {{?I-D.ietf-ccamp-wdm-tunnel-yang}} defines a YANG
data model for WDM tunnels, including flexi-grid tunnels, i.e., the
paths from source to destination through a number of intermediate
nodes.

Impairment-aware traffic engineering topology is described in
{{?I-D.ietf-ccamp-optical-impairment-topology-yang}}.

# Terminology

Refer to {{?RFC7698}} and {{!RFC7699}} for the key terms used in this
document.

The terminology for describing YANG data models is found in
{{!RFC7950}}.  The following terms are defined in {{!RFC7950}} and are
not redefined here:

- client

- server

- augment

- data model

- data node

The following terms are defined in {{!RFC6241}} and are not redefined
here:

- configuration data

- state data

The following terms are defined in {{!RFC8795}} and are not redefined
here:

- TE topology

- TE node

- TE link

- Link Termination Point (LTP)

- Tunnel Termination Point (TTP)

## Requirements Language

{::boilerplate bcp14-tagged}

# Tree Diagram

A simplified graphical representation of the data model is used in
this document.  The meaning of the symbols in these diagrams is
defined in {{?RFC8340}}.

## Prefixes in Data Node Names

In this document, names of data nodes and other data model objects
are prefixed using the standard prefix associated with the
corresponding YANG imported modules, as shown in {{tab-prefixes}}.  It uses
prefixes from {{!I-D.ietf-ccamp-rfc9093-bis}}, {{!RFC8345}}, and {{!RFC8795}}.

| Prefix      | YANG module              | Reference       |
|-------------|--------------------------|-----------------+
| l0-types    | ietf-layer0-types        | \[RFCYYYY]      |
| flexgt      | ietf-flexi-grid-topology | RFC XXXX        |
| nw          | ietf-network             | {{!RFC8345}}    |
| nt          | ietf-network-topology    | {{!RFC8345}}    |
| tet         | ietf-te-topology         | {{!RFC8795}}    |
{: #tab-prefixes title="Prefixes and corresponding YANG modules"}

\[Note to RFC Editor:
Throughout this document, including the YANG module, please replace
XXXX with the RFC number assigned to this document and YYYY with the
RFC number assigned to {{!I-D.ietf-ccamp-rfc9093-bis}}, and update the
revision date of the YANG module to the date of publication.
Please remove this note.]

# Example of Use {#example}

This section illustrates how the flexi-grid topology model is used to
describe a network, so that the role of the augmentations defined in
this document can be understood.  An optical network usually has
multiple transponders, switches (nodes) and links.  {{fig-topo}} shows
a simple topology.

~~~~ ascii-art
      +----------+                                        +----------+
      |  Flexi-  |                                        | Flexi-   |
      |   grid   |                                        |  grid    |
      |  node A  |                                        | node E   |
      |          |        +------+        +------+        |          |
      |          | Link 1 |Flexi-| Link 2 |Flexi-| Link 3 |          |
      |          |<------>| grid |<------>| grid |<------>|          |
      |......... |        |node B|        |node C|        | .........|
      | Trans- : |        +------+        +------+        | : Trans- |
      | ponder : |                                        | : ponder |
      |    A   : |              +----------+              | :    E   |
      |........: |     Link 4   |Flexi-grid|   Link 5     | :........|
      |          |<------------>|   node   |<------------>|          |
      |          |              |    D     |              |          |
      |          |              +----------+              |          |
      +----------+                                        +----------+
~~~~
{: #fig-topo title="Topology Example"}

To describe a flexi-grid network that interconnects transponders A and
E, the flexi-grid topology YANG model is populated with all the
elements of the network:

- The transponders within nodes A and E are represented as Tunnel
Termination Points (TTPs).  The identifiers, addresses
and interfaces of nodes A and E are also provided.

- Nodes B, C and D are described in the same way, with their
identifiers, addresses and interfaces.

- Links 1 to 5, which interconnect the nodes, are described together
with the flexi-grid labels that are available on each of them.

- Other information, such as the slot frequency and granularity, is
also provided.

# Overview of the Flexi-Grid Topology Model

This document describes the data model for flexi-grid topology.  As a
classic traffic engineering (TE) technology, flexi-grid provides
Wavelength Division Multiplexing (WDM) switching in transport
networks.  Therefore, the YANG data model defined in this document
extends the generic TE network topology data model {{!RFC8795}}.
Specifically, the "ietf-flexi-grid-topology" YANG module augments the
"ietf-te-topology" module following the guidelines provided in
{{Section 6 of !RFC8795}}.

Per the definition of {{?RFC8309}} and {{?RFC8969}},
the YANG data model defined in this document is a network model.

Common types, identities, and groupings defined in {{!I-D.ietf-ccamp-rfc9093-bis}} are
reused in this document.

{{fig-model-hierarchy}} illustrates the augmentation relationship
between the "ietf-flexi-grid-topology" and "ietf-te-topology" YANG
modules.

~~~~ ascii-art
                        +-------------------------+
           TE generic   |    ietf-te-topology     |
                        +-------------------------+
                                     ^
                                     |
                                     | Augments
                                     |
                        +------------+-------------+
           Flexi-Grid   | ietf-flexi-grid-topology |
                        +--------------------------+
~~~~
{: #fig-model-hierarchy title="Relationship between Flexi-Grid and TE topology models"}

The entities and TE attributes, such as node, termination points and
links, are still applicable for describing a flexi-grid topology and
the model presented in this document only specifies the technology-
specific attributes/information.

The flexi-grid specific attributes and label format are defined in
{{!RFC7699}}, including the grid type, nominal central frequency granularity, slot width
granularity, n and m parameters.  A collection of common data types
have also been specified in {{!I-D.ietf-ccamp-rfc9093-bis}}, and used in this document for
augmentation of the generic TE topology model.

The following subsections describe the augmentations using excerpts
of the tree diagram.  The complete tree diagram of the module is
provided in {{tree}}.

## Augmentations for Flexi-Grid Topology and Node

This module adds a small number of flexi-grid specific attributes to
the generic TE topology.

Following the guidelines in {{!RFC8795}}, a flexi-grid-topology network-
type is specified as the indicator of flexi-grid in the topology as
shown in {{fig-network-type}}.

~~~~ ascii-art
       augment /nw:networks/nw:network/nw:network-types/tet:te-topology:
         +--rw flexi-grid-topology!
~~~~
{: #fig-network-type title="Flexi-Grid Topology Augmentation"}

A network can contain more than one technology.
The flexi-grid-node presence container shown in {{fig-node-type}} therefore
identifies which TE nodes of the network are flexi-grid nodes.

~~~~ ascii-art
          augment /nw:networks/nw:network/nw:node/tet:te
                  /tet:te-node-attributes:
            +--rw flexi-grid-node!
~~~~
{: #fig-node-type title="Flexi-Grid Node Augmentation"}

It is assumed that all the flexi-grid nodes are reconfigurable.

## Bandwidth Augmentation

No bandwidth augmentations are needed for this YANG module.

As described in Section 4.2 of {{!RFC7699}}, there is some overlap
between bandwidth and label in Layer 0.

The flexi-grid label resource information described in {{flexi-label}},
is sufficient to also describe the spectrum resources within a flexi-
grid network.  Therefore, the model does not define any augmentation
for the te-bandwidth containers defined in {{!RFC8795}}.

## Label Augmentation {#flexi-label}

The model augments all the occurrences of the label-restriction list
in {{!RFC8795}} with flexi-grid technology specific attributes using the
flexi-grid-label-range-info grouping defined in {{!I-D.ietf-ccamp-rfc9093-bis}}.

A network can contain more than one technology, therefore the
flexi-grid-label-range presence container identifies which label restriction
are providing flexi-grid label ranges. The leaves of the flexi-grid-label-range 
container have no default values. When a leaf is not present, no restriction on 
that parameter is reported, and the values that are supported are implementation
specific.

Moreover, following the guidelines in {{!RFC8795}}, the model augments
all the occurrences of the label start, label end, label step and label hop
with the flexi-grid technology specific attributes using
the flexi-grid-label-start-end, flexi-grid-label-step and flexi-grid-label-hop groupings
defined in {{!I-D.ietf-ccamp-rfc9093-bis}}.
The attributes of a label start, label end or label hop are placed within
a flexi-grid-label container, and those of a label step within a
flexi-grid-label-step container, so that the technology of the label
is explicit in the encoded data.

When flexi-ncfg is not present its default value (6.25 GHz) applies.
The flexi-n-step leaf has no default value; when it is not present,
every value of N within the range is available.

Apart from the flexi-grid-topology network type itself, the
augmentations of the data nodes that are located within a network
are conditional: they are valid only when the flexi-grid-topology
network type is present in the network that contains them.  The
augmentations of the TE link templates carry no such condition.  The
templates are located under /nw:networks/tet:te/tet:templates, that
is, outside any network, and therefore there is no network type
against which a condition could be evaluated.

# YANG Module for Flexi-Grid Topology

The ietf-flexi-grid-topology module imports modules defined in
{{!RFC8345}}, {{!RFC8795}} and {{!I-D.ietf-ccamp-rfc9093-bis}}, and
refers to {{?RFC7698}} and {{!RFC7699}}.

~~~~ yang
{::include ./ietf-flexi-grid-topology.yang}
~~~~
{: sourcecode-markers="true" sourcecode-name="ietf-flexi-grid-topology@2026-12-09.yang"}

# Security Considerations

This section is modeled after the template described in Section 3.7.1
of {{?RFC9907}}.

The "ietf-flexi-grid-topology" YANG module defines a data model that
is designed to be accessed via YANG-based management protocols, such
as the Network Configuration Protocol (NETCONF) {{?RFC6241}} and
RESTCONF {{?RFC8040}}.  These YANG-based management protocols (1) have
to use a secure transport layer (e.g., SSH {{?RFC4253}}, TLS
{{?RFC9846}}, and QUIC {{?RFC9000}}) and (2) have to use mutual
authentication (e.g., for SSH, the SSH Authentication Protocol
{{?RFC4252}}).

The Network Configuration Access Control Model (NACM) {{!RFC8341}}
provides the means to restrict access for particular NETCONF or
RESTCONF users to a preconfigured subset of all available NETCONF or
RESTCONF protocol operations and content.

There are a number of data nodes defined in this YANG module that are
writable/creatable/deletable (i.e., "config true", which is the
default).  All writable data nodes are likely to be reasonably
sensitive or vulnerable in some network environments.  Write
operations (e.g., edit-config) and delete operations to these data
nodes without proper protection or authentication can have a negative
effect on network operations.  The following subtrees and data nodes
have particular sensitivities/vulnerabilities:

flexi-grid-topology:
: This presence container is added to the network types of a network
  and identifies the network as a flexi-grid network.  The other data
  nodes that this module adds to a network are valid only when it is
  present.  Creating it in a network that is not a flexi-grid network
  misrepresents the technology of that network to the clients of the
  topology; deleting it invalidates the flexi-grid specific data of
  the network.

flexi-grid-node:
: This presence container is added to the TE node attributes and
  identifies a TE node as a flexi-grid node.  An unauthorized change
  misrepresents the switching technology of the node, which can lead
  to paths being computed through nodes that cannot support them or to
  capable nodes being excluded.

flexi-grid-label-range:
: This container and its child nodes (grid-type, priority,
  slot-width-granularity, min-slot-width-factor and
  max-slot-width-factor) are added to the label restrictions of TE
  links, TE link templates, connectivity matrices and TTP local link
  connectivities.  They describe the frequency ranges and the slot
  widths that are available for use.  Incorrect values can cause path
  computation to fail, to exclude spectrum that is available, or to
  select spectrum that is not available or not supported, resulting in
  failures to set up services, inefficient use of the spectrum, or
  interference with existing services.

flexi-grid-label and flexi-grid-label-step:
: These containers and their child nodes (flexi-n, flexi-m,
  flexi-ncfg, flexi-n-step and the frequency-slots container) are
  added to the label-start, label-end, label-step and label-hop
  occurrences of the TE topology model.  They identify the frequency
  slots that bound a label restriction and the frequency slots that
  are used by the hops of underlay paths.  Incorrect values have the
  same effects as those described for flexi-grid-label-range and, for
  underlay paths, misrepresent the spectrum that is in use.

Some of the readable data nodes in this YANG module may be considered
sensitive or vulnerable in some network environments.  It is thus
important to control read access (e.g., via get, get-config, or
notification) to these data nodes.  Specifically, the following
subtrees and data nodes have particular sensitivities/vulnerabilities:

- All the data nodes listed above, including where they appear as
  read-only state data in the information-source-entry lists of TE
  nodes and TE links.  They reveal which networks and nodes use
  flexi-grid technology, the spectrum that each node and link
  supports, and the spectrum that is available or in use.  This
  information describes the capacity and the utilization of the
  optical network of an operator; it may be commercially sensitive and
  could be used to prepare an attack on the network.

This YANG module uses groupings from other YANG modules that define
nodes that may be considered sensitive or vulnerable in network
environments.  Refer to the Security Considerations of
{{!I-D.ietf-ccamp-rfc9093-bis}} for information as to which nodes may
be considered sensitive or vulnerable in network environments.

The data nodes defined in this module are added to the data models
defined in {{!RFC8345}} and {{!RFC8795}}.  The security considerations
of those documents also apply.

# IANA Considerations

IANA is requested to register the following URI in the "ns" registry
within the "IETF XML Registry" group {{!RFC3688}}:

~~~~
   URI:  urn:ietf:params:xml:ns:yang:ietf-flexi-grid-topology
   Registrant Contact:  The IESG
   XML:  N/A; the requested URI is an XML namespace.
~~~~

IANA is requested to register the following YANG module in the "YANG
Module Names" registry {{!RFC6020}} within the "YANG Parameters"
registry group.

~~~~
   Name:  ietf-flexi-grid-topology
   Maintained by IANA?  N
   Namespace:  urn:ietf:params:xml:ns:yang:ietf-flexi-grid-topology
   Prefix:  flexgt
   Reference:  RFC XXXX
~~~~

--- back

# Tree Diagram of the Flexi-Grid Topology Model  {#tree}

The complete tree diagram of the ietf-flexi-grid-topology module is
shown below.  The meaning of the symbols is defined in {{?RFC8340}}.

> The tree diagrams include nodes that are marked as obsolete:
the "flexi-grid-channel-spacing" leaf and the "super" case with its "subcarrier-flexi-n" list.
> These nodes are not defined in this document.
> They are part of the groupings imported from "ietf-layer0-types" {{?I-D.ietf-ccamp-rfc9093-bis}},
where they are obsolete, and they are replaced by the "flexi-ncfg"
leaf and by the "multi" case with its "frequency-slots" container, respectively.

~~~~ ascii-art
{::include-fold ./ietf-flexi-grid-topology.tree}
~~~~
{: artwork-name="ietf-flexi-grid-topology.tree"}

# JSON Example

This appendix provides an example of a JSON-encoded {{?RFC7951}} instance configuration data tree
that instantiates the "ietf-flexi-grid-topology" module for the flexi-grid topology
depicted in {{fig-topo}} of {{example}}.
The JSON payload is folded using the mechanism defined in {{?RFC8792}}.

Because the links within the flexi-grid network are bidirectional and symmetrical,
link attributes (e.g., support for flexi-grid switching capability and the flexi-grid label range)
are instantiated only on the link representing the forward direction.
The link representing the reverse direction is instantiated without any
attributes other than its name to indicate this symmetry.

~~~~ json
{::include-fold json/flexi-grid-topology-example.json}
~~~~

# Acknowledgments
{:numbered="false"}

The work presented in this document has been partially funded by the
European Commission under the project H2020 METRO-HAUL (Metro High
bandwidth, 5G Application-aware optical network, with edge storage,
compUte and low Latency), Grant Agreement number: 761727.

This work is also partially funded by the Spanish State Research
Agency under the project AgileMon (AEI PID2019-104451RB-C21) and by
the Spanish Ministry of Science, Innovation and Universities under
the program for the training of university lecturers (Grant number:
FPU19/05678).

Thanks to Adrian Farrel for reviewing this document and assisting
with conversion to XML.

The authors would like to thank
Mahesh Jethanandani and Xufeng Liu
for their
YANG doctor
early reviews.

The authors would like to thank
Dhruv Dhody
for their
Routing Area Directorate (Rtgdir)
IETF LC review.

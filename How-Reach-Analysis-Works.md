# How Reach Analysis Works

This document attempts to explain in detail how Reach does what it does. The anticipated benefits of this document are: A) to help the creators of Reach to design and reflect on Reach's architecture, and B) to inform curious outsiders about Reach's unique implementation approach.

## The Objective

Reach is a tool that aims to determine what network communication is possible between two places of interest, particularly when this communication occurs across a network within a public cloud provider.

## The Process

1. The user asks Reach if a "source" can communicate with a "destination" across a network. The source and destination are both referred to as "subjects".
1. Reach makes sure that what the user is specifying as "subjects" are actual points that exist on a network. Reach also makes sure that for at least one of the subjects, the user provided more than just an IP address or hostname. Reach needs at least one subject about which it can query for more information. For example, if Reach knows that one of the subjects is an EC2 instance in AWS, it can query AWS for more information about the EC2 instance, like its VPC, its security group rules, etc. If the user merely asked in a vacuum, "can 10.0.1.56 talk to 8.8.8.8?", Reach would have no context, and thus it couldn't proceed with its analysis steps.
1. Reach builds a local in-memory collection of all of the resources it might possibly need during its analysis. Starting with the subjects as the first resources in the collection, it recursively discovers related resources for all already-discovered resources until it runs out of resources to look up. It calls this chaining of related resources the "resource graph". This collection will be used later to look up information about resources during various analysis steps. **Technical note:** We'll talk more later about "resource domains", but a "domain" here means AWS vs. GCP vs. Azure, and so on. Reach also has a special domain called "generic", which is used when a subject is idenfitied only by its IP address or hostname. Reach builds resource graphs only for _non-generic_ resources.
1. For each subject, Reach determines what, if any, "subject points" the subject has. Each subject point represents a unique IP address that can be used to address the associated subject. For example, if Reach discovers that the subject is an EC2 instance, and this EC2 instance has two network interfaces attached to it, and each of these network interfaces has two IP addresses, then this subject would have four subject points. (This needs delving into — calculating addressable IP addresses is more complicated than it seems, particular when public IP addresses map to private IP addresses, and when other kinds of NAT occur.)
1. Reach should now have one or more subject points for the source, and one or more subject points for the destination. It then creates all the possible pairings of a single source subject point to a single destination subject point. The number of pairings should be the product of the number of source subject points and the number of destination subject points.
1. For each pairing of subject points, Reach attempts to construct two "network paths" — a _forward_ network path from the source to the destination, and a _return_ network path from the destination to the source. A network path is composed of a series of hops, or "network points", through which network traffic flows. It's possible for there to be more than one network path for any given pair of source and destination subject points (double check this). It's also possible for Reach to be unable to construct any network paths for a given pair of subject points. In this case, Reach determines that network traffic **cannot** be routed from source to destination using these subject points. If no pairs of subject points yielded any network paths, the analysis is over — there is no path for network traffic to flow from the source to the destination.
1. Each network path is comprised of one or more "network path segments". The definition of a network path segment resembles that of a network path: both are defined as a series of network points. As Reach is constructing the network path, it considers a new network path segment to have begun when a network point changes something about the network traffic's content other than IP addresses — basically, this means NAT/PAT occurs at the network point. The reason we're segmenting the network path using this criterion will be made clear later on.
1. For each network path, Reach examines each network point, and it generates one or more "factors" that describe what network traffic is allowed to flow through this point. After the whole network path has been traversed in this way, the result is a collection of factors. The method of generating each kind of factor is dependent on one or more domain-specific resources. Additionally, in order to generate a factor, Reach takes as input the current direction of flow being analyzed, as well as the current source and destination IP addresses used on IP packets (in this instance, we're referring to header values on IP packets, not the "source" and "destination" subjects).
1. Every generated factor contains a data structure called "traffic content", which is a multi-dimensional set of what kind of traffic is allowed. For example, the traffic content might represent "all network traffic", or "no network traffic", or "all UDP traffic", or "only TCP port 443 traffic", or "only UDP ports 50-100 and TCP ports above 1023", etc. Because a "traffic content" structure is a kind of set, traditionally set math operations can be performed on traffic contents. For example, you can intersect two traffic contents.
1. When all factors have been generated, Reach is ready to determine what traffic can flow from the source to destination, and then back to the source. The methods for assessing the forward network path and the return network path are differet.
1. To assess connectivity for the forward network path, Reach takes the intersection of all factors' traffic contents associated with the network path. The result is a traffic content data structure that depicts what kinds of IP traffic can flow from the source to the destination (but not necessarily back).
1. To assess the ability for traffic to return from the destination to the source, which is required for most types of network communication, Reach takes a "map-reduce" approach. Reach maps each network path segment to a single traffic content by intersecting all factors' traffic contents for that network path segment. Reach also then maps each resulting traffic content to a "simplified traffic content". This data structure is drastically simpler than the full traffic content, because for each IP protocol, the data structure does not attempt to describe all possible states of the set space; instead, it states that the set space is fully occupied, partially occupied, or not at all occupied. This results in semantics like, "all TCP traffic", "some TCP traffic", and "no TCP traffic". Now that each network path segment has been mapped to a simplified traffic content, a reducing operation is applied to the set of simplified traffic contents. Each IP protocol is allowed to have its own logic for how you take a set of "all/some/none" values and produce a singular value to describe how certain the IP protocol could operate successfully, from the set of ["guaranteed success", "possible failure", and "guaranteed failure"].
1. At the end of analysis, Reach can tell the user every possible path there is for network traffic to flow from the source to the destination, and, for each of these paths, what kinds of network communication would be successful or not.

## Glossary

To be defined:

Resource

Subject

Source

Destination

Network Path

Network Point

Subject Point

Resource Collection

Resource Graph

Resource Domain

Resource Kind

Resource ID

Resource Provider

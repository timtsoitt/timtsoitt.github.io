---
title: "How to conserve IPv4 addresses in Amazon EKS"
description: "How prefix delegation lets an EKS node run more pods and how custom networking keeps pod growth from consuming your private IPv4 address space."
date: 2022-05-20
updatedDate: 2026-12-09
tags: [AWS, EKS, Kubernetes, Networking]
---

_**Author's note, December 2026.** I first published this post in May 2022. For this update, I've clarified how prefix delegation affects pod density and how custom networking helps conserve IPv4 addresses._

When I was designing EKS clusters from the ground up, one question was hard to answer. How many IP addresses would I need in the long run? That depends on how many pods you run, but you do have some control over where those addresses come from.

## How pods get their IP addresses

Both features in this post use the Amazon VPC CNI plugin. Here's how it works on EC2. A node group gives you a group of EC2 instances. Each instance can have several network interfaces, called ENIs, and each ENI can hold several IP addresses. The plugin manages those addresses and gives one to each pod. The IP address you see inside the pod is also its address on the VPC network.

## VPC CNI features for IPv4 address management

### Assign address prefixes to your ENIs

Let me show you a simple example. Say an ENI already has its primary IP address and has ten slots left for pod addresses.

- In the default mode, each slot holds one IP address. Ten slots give you **10 pod addresses**.
- With prefix delegation, each slot holds a `/28` block of 16 IP addresses. The same ten slots give you **160 pod addresses**.

Why does that matter? A node can run out of slots while it still has plenty of CPU and memory. Prefix delegation gives that node more pod addresses. Before counting on the extra capacity, check the kubelet's `maxPods` setting. If it still uses the old limit, Kubernetes will stop scheduling pods on the node at that limit, even with addresses to spare. See the [AWS prefix mode guide](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html).

There's another advantage when your cluster scales quickly. Imagine a lot of pods starting at once. As the plugin runs low on addresses, it asks EC2 for more. If EC2 throttles an allocation request, the pods still need addresses, so the plugin retries. During a scale-out, those retries add to the requests already coming in from other nodes. EC2 can throttle the retries too, leaving the cluster stuck in a loop while more pods wait for addresses. With prefix delegation, the plugin gets 16 addresses per prefix. It can make fewer API calls during scale-out, so EC2 is less likely to throttle those requests.

### Give pods their own subnet with custom networking

By default, pods get their IP addresses from the node's subnet. When the plugin needs another ENI for pods, it creates one in that subnet with the same security groups as the node's primary ENI.

The trick is to keep your nodes in the private address space you already use and give your pods a separate range. Say your nodes are in `10.0.0.0/16`. You can add `100.64.0.0/16` to the same VPC, create pod subnets in that range, and configure the plugin to use them. Pods then get their addresses from the new range, leaving the addresses in `10.0.0.0/16` available for nodes and other resources.

Here, `100.64.0.0/10` is the shared address space I picked the pod block from. Only `100.64.0.0/16` is associated with the VPC in this example. Another option for the pod block is `198.19.0.0/16`.

For inbound traffic, put an internal load balancer in a private subnet in `10.0.0.0/16` and have it forward requests to the pods. Clients only need a route to the load balancer. The pod addresses can stay local to the VPC.

What if a pod calls a service in another VPC? With the VPC CNI’s default IPv4 settings, the node replaces the pod’s source IP with its own. The other VPC only needs a route back to the node’s subnet for the reply.

If you preserve the pod's source IP, plan your pod CIDRs across all the networks that need to route to those pods. Say two clusters in different VPCs both call the same service. If both use `100.64.0.0/16` for pods, a return route for that block can't tell the two VPCs apart. You could give one VPC `100.64.0.0/16` and the other `100.65.0.0/16`, after checking both blocks against the ranges already in use. The service's VPC can then route replies for each block to the right VPC.

VPC peering also requires every CIDR in one VPC to be disjoint from every CIDR in its peer. AWS checks the pod blocks even if you only route traffic between the node subnets. See the [AWS peering limitations](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html#vpc-peering-limitations).

## Which feature should you use?

If a node runs out of slots for pod addresses while it still has CPU and memory to spare, look at prefix delegation. If a whole subnet is running out of addresses because nodes and pods share it, look at custom networking. You can enable both if you have both problems.

## Further reading

- [Assign more IP addresses to EKS nodes with prefixes](https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses.html)
- [Deploy pods in alternate subnets with custom networking](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network.html)
- [Walk through a custom networking example](https://docs.aws.amazon.com/eks/latest/best-practices/custom-networking.html)
- [Check pod limits by EC2 instance type](https://docs.aws.amazon.com/eks/latest/userguide/choosing-instance-type.html)

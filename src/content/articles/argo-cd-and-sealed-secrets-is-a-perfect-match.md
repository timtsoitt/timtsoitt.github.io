---
title: "Argo CD and Sealed Secrets is a perfect match"
description: "Why I chose Sealed Secrets for Argo CD and how a Helm proxy chart keeps encrypted secrets alongside the applications that use them."
date: 2022-06-11
updatedDate: 2026-12-08
tags: [Kubernetes, DevOps, Security, Argo CD]
---

_**Author's note, December 2026.** I first published this post in June 2022. As I've been moving my older posts from other websites to this blog, it's been interesting to see where my thinking has changed. I've kept the original meaning here, mostly just tidying up the grammar and explaining a few points in more detail._

## TL;DR

`Sealed Secrets` can work perfectly well with `Argo CD`. It is one of the very best secret management approaches you should consider.

The same idea can apply to Helm, Kustomize, or other GitOps tools.

---

## Introduction

There is no gold standard for secret management in Argo CD. Instead, Argo CD provides you with a list of solutions [here](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/#secret-management), and you have to think it through yourself.

I opted for Sealed Secrets, and I also want to show you how my decision-making process led me to that conclusion.

To start with, we need to consider two questions.

---

### Where should you store your secret?

Although there are many solutions available, there are basically just two ways to store secrets. You can store them in secret management platforms or in Git repositories.

#### Secret management platform approach

I prefer not to use secret management platforms.

An application can use its workload identity and the provider's SDK to read a secret directly. I wanted applications to keep using Kubernetes Secrets without changing their code. With an external store, that means integrating something like a controller to sync the values into the cluster.

For me, managing the store and that integration introduces **too much complexity**, and we know that complexity means more errors, bugs, and human mistakes...

#### Git repository approach

You can upload encrypted secrets to your repository together with your Kubernetes manifests. With Sealed Secrets, Argo CD applies the SealedSecret manifest during sync. The controller in the destination cluster uses its private key to decrypt the data and create the Kubernetes Secret. That keeps everything together in Git without giving Argo CD the private key.

<aside class="callout callout--green" aria-labelledby="secret-management-guidance">
<p class="callout-title" id="secret-management-guidance">
<span class="callout-label">Info · Added in <time datetime="2026-12">December 2026</time></span>
Current Argo CD guidance on secrets
</p>

Argo CD [recommends managing secrets in the cluster where your application runs](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/#destination-cluster-secret-management). Sealed Secrets follows that model.

</aside>

---

### How should you ingest your secret?

Now we're moving on to the Git repository approach. Let's review the available solutions.

#### Helm Secrets

Helm Secrets is a popular choice among people who use Helm. With Helm Secrets installed on the Argo CD repo-server, the plugin decrypts encrypted values files there so Helm can render the chart.

However, it is also too complicated for me.

First of all, to integrate Helm Secrets with Argo CD, you have to make some modifications, as shown in the [tutorial](https://github.com/jkroepke/helm-secrets/wiki/ArgoCD-Integration). Again, these complexities always lead to many issues.

Moreover, there is no simple way to prevent someone from committing unencrypted values files because these are normal YAML files.

Lastly, we know that Argo CD allows us to specify multiple values files. So now you have a mix of unencrypted and encrypted values files. How can you tell whether one value unintentionally overrides another? Ideally, we want to avoid decrypting secret files, but now we may have to do so.

#### Sealed Secrets

Sealed Secrets is a general-purpose secret management solution. Even if you don't use Argo CD, you can still use it to encrypt secrets.

It is simple to use.

1. When you install Sealed Secrets in your cluster, it creates a controller that manages an RSA certificate internally.
2. Then you use the `kubeseal` utility, a CLI tool provided by Sealed Secrets, to encrypt Secret resources into SealedSecret resources.
3. Whenever you apply SealedSecret resources, the controller will decrypt them into Secret resources.

```bash
# Sample usage
printf '%s' bar |
  kubectl create secret generic mysecret --dry-run=client --from-file=foo=/dev/stdin -o yaml |
  kubeseal --format yaml > mysealedsecret.yaml
kubectl create -f mysealedsecret.yaml
```

Let's discuss the benefits of using Sealed Secrets.

Firstly, **everything is K8s-native**. When you're doing development work, you can simply reference Secret resources. When you're ready to commit your code, you just need to use kubeseal to encrypt them with a single command.

Secondly, you can block commits containing Secret resources by setting up a [pre-commit hook](https://github.com/k8s-at-home/sops-pre-commit).

Thirdly, this can help avoid unintended value overrides. Secrets remain secrets.

You can [bring your own key](https://github.com/bitnami-labs/sealed-secrets/blob/main/docs/bring-your-own-certificates.md). I find this quite useful because it allows you to share the same secret across multiple clusters.

---

## How to use Sealed Secrets with Argo CD

Suppose your application's Helm chart lets you reference an existing Secret by name. You can set that name in `values.yaml`, but Helm only renders the resources the chart defines. If the chart has no template for a SealedSecret and no way to supply extra manifests, you need somewhere to define the SealedSecret that the controller will turn into that Secret.

A **proxy chart** lets you deploy both resources together. Put the proxy chart in your deployment repository, list the application chart under `dependencies` in `Chart.yaml`, and put your SealedSecret manifest in `templates/`. Point Argo CD at the proxy chart. Helm then renders the application and the SealedSecret together. In this layout, Helm automatically loads `values.yaml` from the proxy chart root. A single-source Git Application can also load values files elsewhere in the same repository through [`helm.valueFiles`](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/#values-files).

```text
# Example proxy chart
├── Chart.yaml
├── templates
│   └── sealed-secret.yaml
└── values.yaml
```

---

Here's how the two repositories fit together when you use a proxy chart.

**Base charts repository.**
All your target charts are stored here, and your proxy charts will use them as subcharts.

**Proxy charts repository.**
This is where Argo CD syncs with your proxy charts, which represent the desired application state.

---

Using a proxy chart is a very useful technique. Sometimes you want to customise a chart, but modifying the target chart directly isn't ideal (maybe you're referencing a public chart). You can use this technique to tailor the chart to your needs.

Suppose two regional deployments use the same database credential. They can use different Helm values files and still deploy one SealedSecret if both controllers have the private key used to unseal it. The [default strict scope](https://github.com/bitnami/sealed-secrets#scopes) also requires the same Secret name and namespace in both regions. If the keys, names, or namespaces differ, seal the credential separately for each target.

```text
# Maybe you want to reuse the same database credential for deployments in all regions?
├── Chart.yaml
├── templates
│   └── sealed-secret.yaml
├── region-a-values.yaml
└── region-b-values.yaml
```

---

## Exercise

I've put together a minimal setup so you can try my approach.

You can check out my repository at <https://github.com/timtsoitt/argocd-proxy-charts> and follow the instructions.

---

## Conclusion

As with shoes, one size doesn't fit all, but keeping things simple is always good practice. We see great value in using Sealed Secrets with Argo CD because it avoids introducing too many dependencies or too much complexity.

# istio-csr, cert-manager and sidecar proxies (Pilot)

Who issues which certificate, and when? How the pieces interact in an Istio mesh with an external CA.

## Overview

| Component | Role | Signs? | Holds the private key? |
|---|---|---|---|
| **cert-manager** | CA integration (Issuer), certificate lifecycle | yes, with the intermediate CA | the intermediate key, unless Vault or an external CA holds it |
| **istio-csr** | Bridge between Istio and cert-manager (companion project of cert-manager, not a plugin) | no | no |
| **istiod (Pilot)** | Control plane, distributes configuration via xDS | no (with istio-csr) | only its own |
| **pilot-agent** | Process in the sidecar container: generates the key, sends the CSR, rotates, feeds Envoy via SDS | no | yes, inside the pod |
| **Envoy** | mTLS, routing, policy enforcement | no | uses it |

**In short:** cert-manager signs. istio-csr forwards the CSR. The pilot-agent generates the key inside the pod. istiod distributes only configuration, never certificates.

> Note: "Pilot" is istiod, the control plane. The **pilot-agent** is a different process that runs inside each sidecar. The pilot-agent asks for the certificate, not istiod.

## How the pieces work together

![istio-csr, cert-manager and sidecar proxies](svg/overview-flow.svg)

1. **Setup (one-time):** create a ClusterIssuer in cert-manager, install istio-csr, install Istio so that the CA address points at istio-csr and istiod's built-in CA is switched off.
2. **Root CA bundle:** istio-csr distributes it as the `istio-ca-root-cert` ConfigMap into the namespaces.
3. **CSR:** the pilot-agent generates the private key inside the pod and sends the CSR to istio-csr, authenticating with the ServiceAccount token. istiod is not in this path.
4. **CertificateRequest:** istio-csr validates the token via TokenReview and creates a cert-manager `CertificateRequest` with the SPIFFE ID as URI SAN.
5. **Signing:** cert-manager signs with the intermediate CA via the Issuer (the root CA stays offline), and istio-csr returns the leaf certificate plus the intermediate chain.
6. **SDS:** the pilot-agent hands key and certificate to Envoy. Rotation is automatic (default 24 h).
7. **xDS:** istiod delivers configuration, endpoints and mTLS policy. It does not deliver certificates.
8. **mTLS:** both Envoys verify the chain and the SPIFFE ID. `AuthorizationPolicy` builds on that.

## How istio-csr links Istio and cert-manager

- It implements Istio's CA gRPC API (`IstioCertificateService`, method `CreateCertificate`), so the pilot-agent treats it like a normal Istio CA.
- The pilot-agents are configured to send CSRs to istio-csr's address, and istiod's own CA server is disabled. Check the exact setting names against the istio-csr install docs for your versions.
- On the cert-manager side it only uses the `CertificateRequest` resource.
- istiod's own serving certificate comes from cert-manager as a normal `Certificate` resource.

## Variants of the signing back end

istio-csr and the pilot-agent behave the same in all variants. Only the issuer behind cert-manager changes.

### Variant A: Vault PKI behind cert-manager

![Vault PKI variant](svg/variant-vault-pki.svg)

- cert-manager uses its built-in `Vault` issuer and authenticates to Vault, for example via Kubernetes auth.
- Vault holds the intermediate key, so the key never enters the cluster.
- The Vault role must allow URI SANs, because Istio identities are SPIFFE IDs.
- Many clusters can each get their own intermediate under one root.

### Variant B: only the customer CA may sign (no intermediate)

![Customer CA variant](svg/variant-customer-ca.svg)

- Use the issuer type that matches the customer CA: ACME (built in), or an external issuer controller for ADCS, EJBCA, Venafi or step-ca.
- Load: one request per pod per rotation (default lifetime 24 h). Check that the customer CA can handle it.
- Availability: if the CA is down, new pods get no certificate, and running pods live until their certificate expires.
- The CA's certificate profile must allow the URI SAN and the right key usages.
- Preferred alternative: ask the customer for a constrained subordinate CA (name constraints, path length 0), so you are not in their request path.

## Demo commands

```bash
kubectl get clusterissuer,certificate -A
kubectl get certificaterequest -A
istioctl proxy-config secret <pod> -n <ns>
istioctl proxy-status
```

`istioctl proxy-config secret` shows the chain up to your own CA, which is the visible proof that cert-manager and not istiod signed.

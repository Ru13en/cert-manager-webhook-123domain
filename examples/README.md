# Webhook example

This example installs the webhook chart in the `cert-manager` namespace and
uses a namespaced Issuer in `issuer-namespace`. It requests a certificate from
the Let's Encrypt staging service.

Before applying, replace the API credential placeholders in
`credentials-secret.yaml`, the ACME email in `issuer.yaml`, and `example.com`
in `certificate.yaml` with your own values. The domain must be managed by your
123domain account. The staging endpoint is intended for testing; use the
Let's Encrypt production endpoint after verifying the setup.

Apply the resources in order:

```sh
kubectl apply -f examples/namespace.yaml

helm upgrade --install cert-manager-webhook-123domain \
  ./deploy/cert-manager-webhook-123domain \
  --namespace cert-manager \
  --create-namespace \
  --values examples/values.yaml

kubectl apply -f examples/credentials-secret.yaml
kubectl apply -f examples/issuer.yaml
kubectl apply -f examples/certificate.yaml
```

Cert-manager must already be installed in the `cert-manager` namespace. The
chart values grant the webhook access to the Secret in `issuer-namespace`;
the Issuer and Certificate must use that same namespace.

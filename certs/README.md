# Generate certificates

```sh
openssl req -x509 -nodes -days 36500 -newkey rsa:4096 -keyout tls.key -out tls.crt -subj "/CN=localhost/O=Local Dev" -addext "subjectAltName = DNS:localhost,DNS:*.localhost,IP:127.0.0.1"
```

## Create secret yaml
generate the secret file for traefik or others
```sh
kubectl create secret tls traefik-tls-secret --cert=tls.crt --key=tls.key  -n ingress-traefik --dry-run=client -o yaml > traefik-tls-secret.yaml
```
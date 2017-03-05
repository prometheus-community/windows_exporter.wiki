# Example reverse proxy configuration using [Caddy Server](https://caddyserver.com/)

```
localhost:8080

gzip
log    access.log
proxy  / localhost:9182

tls "c:/client/cert.pem" "c:/client/cert-key.pem" {
	clients	"C:/client/intermediate_masters_ca.pem"
}
```
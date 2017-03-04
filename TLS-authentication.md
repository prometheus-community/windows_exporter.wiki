# Example reverse proxy configuration using [Caddy Server](https://caddyserver.com/)

```
localhost:8080

gzip
browse
ext    .html
log    access.log
proxy  /metrics localhost:9182

tls "c:/client/cert.pem" "c:/client/cert-key.pem" {
	clients	"C:/client/intermediate_masters_ca.pem"
}
```
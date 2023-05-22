This wiki page is for documenting the steps for adding Varnish Cache support to `t3c`.

## ATS Configuration to VCL Mapping

This section discusses mapping ATS [configuration files](https://docs.trafficserver.apache.org/admin-guide/files/index.en.html) to VCL (Varnish Configuration Language).

This mapping is only in the context of Traffic Control so some of the functionality of ATS configuration files might not be addressed.

### ip_allow.yaml

From [ipallowdotyaml.go](https://github.com/apache/trafficcontrol/blob/master/lib/go-atscfg/ipallowdotyaml.go):

- No conditions are set on outbound connections.
- Only methods with conditions are: `PUSH`, `DELETE` and `PURGE`.
- localhost is trusted.

One way to meet the previous specification:

- Use `acl` for each method containing only allowed ips for that method.
- At the start of `vcl_recv` check for each method with the matching `acl`.

Example:

```vcl
acl purgers {
  ...
  "127.0.0.1";
}

sub vcl_recv {
  if (req.method == "PURGE") {
    if (!client.ip ~ purgers) {
      return (synth(405, "Not allowed."));
    }
      return (purge);
  }
}
```
### cache.config

From [cachedotconfig.go](https://github.com/apache/trafficcontrol/blob/master/lib/go-atscfg/cachedotconfig.go):

- `never-cache` is the only specified action so the config is only used to disable caching for some origins

There are multiple ways to achieve that in VCL using VMODs, one of them:

Using [`selector`](https://code.uplex.de/uplex-varnish/libvmod-selector/blob/master/README.rst) VMOD to make a set of the specified origins and matching the set with backend response.

Example:

```vcl

import selector;

backend ds1 {
    .host = "my-origin.com";
    .port = "8000";
}

backend ds2 {
    .host = "another-origin.com";
    .port = "80";
}

sub vcl_init {
    new no_cache = selector.set();
    no_cache.add("ds1");
    no_cache.add("ds2");
    ...
}
sub vcl_backend_response {
    if (no_cache.match(beresp.backend.name)) {
        beresp.uncacheable = true;
    }
}
```

### ssl_multicert.config

From [sslmulticertdotconfig.go](https://github.com/apache/trafficcontrol/blob/master/lib/go-atscfg/sslmulticertdotconfig.go):

- only `ssl_cert_name` and `ssl_key_name` are used.
- no `dest_ip` is specified so ATS uses SNI if possible or choose default cert as mentioned in [certificate selection](https://github.com/apache/trafficserver/blob/master/doc/admin-guide/files/ssl_multicert.config.en.rst#certificate-selection).

Varnish doesn't support TLS natively so a solution to that is to use [Hitch](https://hitch-tls.org/). It's commonly used with Varnish to terminate TLS/SSL connections and forward them to Varnish.

To use multiple certs with Hitch we update the configuration in `/etc/hitch/hitch.conf`:

```
frontend = {
    host = "10.10.10.131"
    port = "443"
}
backend = "[127.0.0.1]:8443"

pem-file = {
    cert = "/config/ds.cer"
    private-key = "/config/ds.key"
}
pem-file = {
    cert = "/config/ds2.cer"
    private-key = "/config/ds2.key"
}
write-proxy-v2 = on
```

Hitch will try to use SNI if possible and will default to last cert specified as mentioned in [vhosts](https://github.com/varnish/hitch/blob/master/docs/vhosts.md#virtual-hosts)

Varnish will need to be configured to listen on the backend IP with proxy enabled to get which IP and port client is connected to as mentioned in Hitch [docs](https://github.com/varnish/hitch/blob/master/docs/proxy-protocol.md).

```
varnishd -a :80 -a :8443,PROXY
```

### sni.yaml

From [snidotyaml.go](https://github.com/apache/trafficcontrol/blob/master/lib/go-atscfg/snidotyaml.go):

- only `http2` and `valid_tls_versions_in` are used with each server FQDN

Hitch does not support specifying HTTP/2 or TLS version based on domain. It is only defined on all IPs used.

Example:

```
frontend {
    ...
}

alpn-protos = "h2, http/1.1"
tls-protos = TLSv1.2 TLSv1.3

```

So, It is either supported for all domains on the cache server or not.

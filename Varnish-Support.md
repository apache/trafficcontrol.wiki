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



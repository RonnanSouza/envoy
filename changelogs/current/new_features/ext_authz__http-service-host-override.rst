Added :ref:`host_override
<envoy_v3_api_field_extensions.filters.http.ext_authz.v3.HttpService.host_override>` to the HTTP
service of the ``ext_authz`` filter. When set, the request to the authorization service is sent
with this value as its ``Host`` header instead of the ``Host`` header of the client request.

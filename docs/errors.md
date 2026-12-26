# Errors

`send` and `sendMessage` return the `http.Response` and do not inspect it.
Slack answers `200` with the body `ok`; a revoked or unknown webhook is a
`4xx` response (body such as `no_service`), not an error. A webhook URL that
is not `https://` throws an error of kind `slack`; a transport failure (no
network, refused connection, TLS) throws from `http`. A reply body that is not
UTF-8, such as a proxy's error page, reads as `""`; the status still counts.

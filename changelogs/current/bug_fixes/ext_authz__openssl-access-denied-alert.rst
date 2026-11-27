Fixed a crash, in OpenSSL builds only, where a denied authorization request in a
``ext_authz`` filter resulted in a process exit. Instead, the connection is now
closed with a ``close_notify`` alert. Note that OpenSSL does not offer the
ability to send a custom alert codes, so it still doesn't match the
``access_denied`` alert sent in BoringSSL builds.


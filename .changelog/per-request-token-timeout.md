fix(client): give up on a token for one request after two minutes, as documented

A source set with `api_key_provider`, or one that returns tokens with `expires_in(Duration::ZERO)`, could keep a request waiting for the whole per-attempt timeout, or forever without one. A call that waits for such a token now fails with `RequestError::Credentials` after two minutes, like one that waits for a shared token.

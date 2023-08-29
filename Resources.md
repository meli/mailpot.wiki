# mailpot

## Resources

### Server

- run ssh-key in https://github.com/google/nsjail

### Digests
- https://tools.ietf.org/html/rfc2046#section-5.1.5 `multipart/digest`

### Bounces

- https://meta.discourse.org/t/handling-bouncing-e-mails/45343
- https://en.wikipedia.org/wiki/Variable_envelope_return_path

### Mailpot<->Mail header interaction

- https://en.wikipedia.org/wiki/Address_munging#Alternatives
- https://arc-spec.org
- https://tools.ietf.org/html/rfc2919 `List-ID` header
- https://tools.ietf.org/html/rfc2369 `List-*` headers
- https://tools.ietf.org/html/rfc5064 `Archived-At` header
- https://en.wikipedia.org/wiki/X-No-Archive

#### DMARC
- https://dmarc.org/wiki/FAQ#I_operate_a_mailing_list_and_I_want_to_interoperate_with_DMARC.2C_what_should_I_do.3F
- https://begriffs.com/posts/2018-09-18-dmarc-mailing-list.html

### User extensibility

- rhai

### Modules
- `mpot-workers` ? https://github.com/riker-rs/riker/
- `mpot-postfix` https://docs.mailman3.org/projects/mailman/en/latest/src/mailman/docs/mta.html

#### Archives

Provide an archiver trait through `mpot-core`

- `mpot-archiver` static archives? wasm text search?

#### Storage

Provide a storage trait through `mpot-core` or use `MailBackend` from `melib`?

- `mpot-storage-public-inbox` https://public-inbox.org/README.html
- `mpot-storage-sqlite`
- `mpot-storage-notmuch`
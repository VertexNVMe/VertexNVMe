# cPanel migration checklist for WHM resellers

Use one worksheet per client. Keep the worksheet private. Never put account exports, passwords or customer email in a public repository.

## 1. Check capacity before moving a site

Count files, databases and mail separately. If the source quota already includes mail, count it only once.

| Resource | Example | Check |
| --- | ---: | --- |
| Website files | 3 GB | Include hidden files and configuration |
| Databases | 1 GB | Record the last order ID before export |
| Five mailboxes | 10 GB | Check whether mail stays with another provider |
| Total | 14 GB | Allow additional room for archives and growth |

A reseller with 60 GB and ten clients using 4 GB each has 20 GB free. A 14 GB import leaves only 6 GB before temporary files. Check space for extraction before starting.

## 2. Test while the original site is still live

- [ ] Confirm who controls DNS and save a copy of the current zone.
- [ ] Restore into a separate cPanel account. Check the document root, PHP version and database connection.
- [ ] Use a local hosts override to preview the destination. Keep TLS verification enabled.
- [ ] Test forms with a mailbox you control. Use two independent browsers to confirm that store carts stay separate.
- [ ] Keep scheduled jobs active on only one server. Prevent duplicate invoices and notifications.

## 3. Cut over and verify

Pause writes briefly and synchronize new orders and uploads. Compare the latest order ID and record counts. Update the web records, including IPv6 if enabled. Preserve external MX records. Remove the local override and check the certificate on a second network.

If checkout breaks, pause writes and reconcile new transactions before reverting DNS. Keep the source available until you have verified mail delivery, logs and a restorable backup.

## Further reading

- [cPanel documentation](https://docs.cpanel.net/cpanel/)
- [WHM documentation](https://docs.cpanel.net/whm/)
- [VertexNVMe migration checklist](https://vertexnvme.com/blog/hosting-migration-checklist)

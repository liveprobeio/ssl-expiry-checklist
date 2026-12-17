# Your SSL Certificate Expires Quietly: How to Catch Expiry Before Browsers Warn Your Customers

Your SSL expired at 3am. Nobody told you.

Do you know your SSL expiry date, yes or no? If the answer is no, you are relying on luck, and on a customer or a browser warning to tell you first.

An expired certificate does not fail politely. Browsers show a warning, customers turn back, and checkout stops, silently.

## The checklist

- [ ] Set expiry alerts at 30, 14 and 7 days.
- [ ] Check DNS after registrar or CDN changes.
- [ ] Verify SPF and DMARC after any DNS edit.
- [ ] Review CAA records so renewal is not blocked.
- [ ] Recheck the live certificate after every deploy or migration.

## Check before your users do

LiveProbe is a free website health checker and monitoring tool. Check SSL expiry, DNS, SPF and DMARC before they break. Catch silent breaks before your users do.

Watch the short version: https://youtube.com/shorts/Ils3PAwIlJA

Run the free SSL/DNS check: https://liveprobe.io/tools/ssl-dns-checker?utm_source=github&utm_medium=organic&utm_campaign=ssl_dns

Comment SSL.

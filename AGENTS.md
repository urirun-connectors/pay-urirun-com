# AGENTS.md — urirun-connectors/pay-urirun-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-urirun-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/urirun.com/pay-urirun-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.

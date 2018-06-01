You need at least **v0.2.0** to use this feature!

* Create a symlink for the hook: `ln -s ~/acme-dns-inwx/scripts/acme.sh-inwx ~/.acme.sh/dns_fnx_inwx.sh`
* Issue a test certificate: `acme.sh --dns dns_fnx_inwx --test --issue -d 'example.org' -d '*.example.org'`
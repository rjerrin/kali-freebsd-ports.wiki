dnsmap is a DNS domain name brute forcing tool. Get the port for dnsmap from here https://github.com/rjerrin/kali-freebsd-ports

cd dnsmap

make install clean

tools included :

dnsmap

dnsmap-bulk

jery@bsd:~ % dnsmap
dnsmap 0.30 - DNS Network Mapper by pagvac (gnucitizen.org)

usage: dnsmap <target-domain> [options]
options:
-w <wordlist-file>
-r <regular-results-file>
-c <csv-results-file>
-d <delay-millisecs>
-i <ips-to-ignore> (useful if you're obtaining false positives)

e.g.:
dnsmap target-domain.foo
dnsmap target-domain.foo -w yourwordlist.txt -r /tmp/domainbf_results.txt
dnsmap target-fomain.foo -r /tmp/ -d 3000
dnsmap target-fomain.foo -r ./domainbf_results.txt

jery@bsd:~ % dnsmap-bulk
usage: dnsmap-bulk <domains-file> [results-path]
e.g.:
dnsmap-bulk domains.txt
dnsmap-bulk domains.txt /tmp/

dnsmap github : https://github.com/makefu/dnsmap





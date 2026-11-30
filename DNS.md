### config DOH
```
https://github.com/Ptechgithub/smartSNI#
youtube: https://www.youtube.com/watch?v=D6IM5Nk_Bng
```
### config on server
```
systemctl disable systemd-resolved --now
docker run -d -p 53:53/udp -p 443:443 -p 80:80 --net=host -e PUB_IP=YOUR_PUBLIC_IP -e DNS_ALLOW_ALL=YES --name some-byosh mosajjal/byosh:latest
```
### test other server
```
 nslookup google.com 3.88.158.132
Server:         3.88.158.132
Address:        3.88.158.132#53

Non-authoritative answer:
Name:   google.com
Address: 216.239.38.120
Name:   google.com
Address: 2001:4860:4802:32::78

oto@master-1 ~> dig @3.88.158.132 google.com

; <<>> DiG 9.18.30-0ubuntu0.24.04.2-Ubuntu <<>> @3.88.158.132 google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 3379
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             418     IN      A       216.239.38.120

;; Query time: 16 msec
;; SERVER: 3.88.158.132#53(3.88.158.142) (UDP)
;; WHEN: Mon Jun 30 10:22:10 +0330 2025
;; MSG SIZE  rcvd: 44


curl -I https://registry.k8s.io
curl -I https://docker.io
curl -I https://registry-1.docker.io
curl -I https://auth.docker.io
curl -I https://ghcr.io
curl -I https://quay.io

kubeadm config images list

curl -v https://registry.k8s.io/v2/
```
### Set up on server
```
vim /etc/resolv.conf
nameserver 3.88.158.132
```
```
ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
systemctl stop systemd-resolved
vim /etc/systemd/resolved.conf
```
### open port 53 on server
```
sudo mkdir -p /etc/systemd/resolved.conf.d

sudo tee /etc/systemd/resolved.conf.d/no-stub.conf >/dev/null <<'EOF'
[Resolve]
DNSStubListener=no
EOF
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```
### script test
```
#!/bin/bash

VPS_IP="89.251.9.147"

DOMAINS=(
    codeberg.org
    github.com
    api.github.com
    codeload.github.com
    registry.k8s.io
    registry-1.docker.io
    auth.docker.io
    registry.npmjs.org
    repo.packagist.org
    download.docker.com
    deb.debian.org
    ghcr.io
    quay.io
    gcr.io
)

printf "%-30s %-12s %-12s\n" "DOMAIN" "DIRECT" "BYOSH"

for domain in "${DOMAINS[@]}"; do
    direct=$(curl -4 -s -o /dev/null \
        -w '%{http_code}' \
        --connect-timeout 5 --max-time 10 \
        "https://$domain")

    proxy=$(curl -4 -s -o /dev/null \
        -w '%{http_code}' \
        --connect-timeout 5 --max-time 10 \
        --resolve "$domain:443:$VPS_IP" \
        "https://$domain")

    printf "%-30s %-12s %-12s\n" "$domain" "$direct" "$proxy"
done
```

# Attack Commands and Expected Detections
Attacks run from Kali (192.168.56.30) against the victim agent (192.168.56.20).
Log lines are real output from `/var/log/nginx/lab_access.log` (custom `custom_nginx` format) and default auth log formats.

## 1. Directory brute force (Gobuster)
```bash
gobuster dir -u http://192.168.56.20 -w /usr/share/wordlists/dirb/common.txt
```

**Expected rules:** 100201 (attack tool user agent)

Sample log lines:
```
custom_nginx src=192.168.56.30 method=GET uri=/backup-db status=404 ua=gobuster/3.8.2
custom_nginx src=192.168.56.30 method=GET uri=/xlogin status=404 ua=gobuster/3.8.2
```
→ 100201: `gobuster` in the user agent


## 2. Web vulnerability scan (Nikto)
```bash
nikto -h http://192.168.56.20
```

**Expected rules:** 100202 (path traversal), 100203 (SQLi pattern), 100205 (404 flood)

Sample log lines:
```
custom_nginx src=192.168.56.30 method=GET uri=/manage/log/view?fileNikto=/etc/hosts&base=../../../../../ status=404 ua=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.6280.45 Safari/537.36
```
→ 100202: `../` in the URI

```
custom_nginx src=192.168.56.30 method=GET uri=/forum/ajax/api/hook/decodeArguments?arguments=O%3A12%3A%22vB_dB_Result%22%3A2%3A%7Bs%3A5%3A%22%00%2A%00db%22%3BO%3A17%3A%22vB_Database_MySQL%22%3A1%3A%7Bs%3A9%3A%22functions%22%3Ba%3A1%3A%7Bs%3A11%3A%22free_result%22%3Bs%3A6%3A%22assert%22%3B%7D%7Ds%3A12%3A%22%00%2A%00recordset%22%3Bs%3A25%3A%22system%28%27cat%20%2Fetc%2Fhosts%29%22%3B%7D status=404 ua=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.6280.45 Safari/537.36
```
→ 100203: `%27` in the payload. This is actually a vBulletin PHP object injection / RCE probe, detected only incidentally by the SQLi rule.

```
Web directory scan: 10+ 404s in 60s from 192.168.56.30
```
→ 100205: Multiple (10+) probing attempts in 60 seconds


## 3. SQL injection (curl)
```bash
curl -G "http://192.168.56.20/item.php" --data-urlencode "id=1' UNION SELECT 1,2-- -" 
```

**Expected rules:** 100203 (SQL injection attempt)

Sample log lines:
```
custom_nginx src=192.168.56.30 method=GET uri=/item.php?id=1%27+UNION+SELECT+1%2C2--+- status=404 ua=curl/8.21.0
```
→ 100203: `UNION SELECT` in the URI


## 4. SSH brute force (Hydra)
```bash
hydra -l linux -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.20 
```

**Expected rules:** 100210 (SSH multiple brute force attempts)

Sample log lines:
```
wazuh-agent sshd[1827]: PAM 5 more authentication failures; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.56.30  user=linux
```
→ 100210: Multiple (6+) failed SSH login in 60 seconds
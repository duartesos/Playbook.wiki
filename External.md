## Setup
Things that need to be constantly updated before testing - let's have an alias for this called updates
```
sudo apt update && sudo apt upgrade
pdtm -ua
nuclei-templates -u or nuclei -ut 
sudo nmap --script-updatedb

alias updates='sudo apt update && sudo apt upgrade -y && pdtm -ua && nuclei-templates -u && nuclei -ut && sudo nmap --script-updatedb'
```

### Manual Asset Enumeration (Assets, Ports, Hosts)

Assets
```
cat domains.txt | while read line; do { assetfinder --subs-only "$line"; subfinder -silent -d "$line"; echo "$line" | shuffledns -d "$line" -w ~/Tools/SecLists/Discovery/DNS/sortedcombined-knock-dnsrecon-fierce-reconng.txt -r ~/Tools/resolvers.txt -mode resolve; } ; done | sort -u | dnsx -silent | tee dns-resolved-assets.txt 
```
Ports
```
cat dns-resolved-assets.txt | naabu --passive | sort -u | tee ports.txt 
```
Hosts
```
cat ports.txt | httprobe | sort -u | tee hosts.txt 
```

### Vulnerability Scan
```
cat ports.txt hosts.txt dns-resolved-assets.txt | nuclei -o Vul-scanning.txt -sml -nmhe -nh -rld 30 -H "Testing2025" -itags fuzz,fuzzing -etags dns,ssl,dos,waf -ss template-spray
```

#### Searching Vulnerability Scan results
```
find ../../nuclei-templates/ -name "*cve-2024-56337*" 
```





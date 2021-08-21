Here's a list of all available tools:
- [Port Scanner](https://github.com/NovusEdge/gohack/wiki/Tool-Index#port-scanner)
- [Banner Grabber](https://github.com/NovusEdge/gohack/wiki/Tool-Index#banner-grabber)

***

### Port Scanner

<br>

##### Tool Description
A simple port-scanner implemented in go. 

##### Tool usage and details
```console
[*] Supported aliases for portScanner:
        ps  pscanner  PORTSCANNER  portscanner  PortScanner

[*] Arguments of portScanner
    -end int
        The port to end scanning. (default 1024)
    -protocol string

        Protocol to scan the port on. (tcp/udp) (default "tcp")
    -start int
        The port to start scanning. (default 1)
    -timeout duration
        Timeout for each port scan (default 500ns)
    -domain string
        Domain for the target to scan. (default "scanme.nmap.org")
```

<br>

***

### Banner Grabber

<br>

##### Tool Description
A simple banner-grabber implemented in go. 

##### Tool usage and details
```console
[*] Supported aliases for bannerGrabber:
        bg  bgrabber  BANNERGRABBER  bannergrabber  BannerGrabber

[*] Usage of bannerGrabber:
    -url string
        URL for the target to scan. (default "scanme.nmap.org")
```


***

### Summary

```console
[~] List of tools and their aliases:

BinaryName: portScanner
 Supported aliases for portScanner:
        ps  pscanner  PORTSCANNER  portscanner  PortScanner

BinaryName: bannerGrabber
 Supported aliases for bannerGrabber:
        bg  bgrabber  BANNERGRABBER  bannergrabber  BannerGrabber
```
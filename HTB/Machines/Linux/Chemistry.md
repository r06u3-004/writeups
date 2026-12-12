# Chemistry

Easy

## Recon

### Scan Nmap

```bash
Nmap scan report for 10.129.231.170
Host is up, received user-set (0.15s latency).
Scanned at 2025-03-02 18:51:48 EST for 104s
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE REASON         VERSION
22/tcp   open  ssh     syn-ack ttl 63 OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 b6:fc:20:ae:9d:1d:45:1d:0b:ce:d9:d0:20:f2:6f:dc (RSA)
| ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCj5eCYeJYXEGT5pQjRRX4cRr4gHoLUb/riyLfCAQMf40a6IO3BMzwyr3OnfkqZDlr6o9tS69YKDE9ZkWk01vsDM/T1k/m1ooeOaTRhx2Yene9paJnck8Stw4yVWtcq6PPYJA3HxkKeKyAnIVuYBvaPNsm+K5+rsafUEc5FtyEGlEG0YRmyk/NepEFU6qz25S3oqLLgh9Ngz4oGeLudpXOhD4gN6aHnXXUHOXJgXdtY9EgNBfd8paWTnjtloAYi4+ccdMfxO7PcDOxt5SQan1siIkFq/uONyV+nldyS3lLOVUCHD7bXuPemHVWqD2/1pJWf+PRAasCXgcUV+Je4fyNnJwec1yRCbY3qtlBbNjHDJ4p5XmnIkoUm7hWXAquebykLUwj7vaJ/V6L19J4NN8HcBsgcrRlPvRjXz0A2VagJYZV+FVhgdURiIM4ZA7DMzv9RgJCU2tNC4EyvCTAe0rAM2wj0vwYPPEiHL+xXHGSvsoZrjYt1tGHDQvy8fto5RQU=
|   256 f1:ae:1c:3e:1d:ea:55:44:6c:2f:f2:56:8d:62:3c:2b (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBLzrl552bgToHASFlKHFsDGrkffR/uYDMLjHOoueMB9HeLRFRvZV5ghoTM3Td9LImvcLsqD84b5n90qy3peebL0=
|   256 94:42:1b:78:f2:51:87:07:3e:97:26:c9:a2:5c:0a:26 (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIELLgwg7A8Kh8AxmiUXeMe9h/wUnfdoruCJbWci81SSB
5000/tcp open  upnp?   syn-ack ttl 63
| fingerprint-strings: 
|   GetRequest: 
|     HTTP/1.1 200 OK
|     Server: Werkzeug/3.0.3 Python/3.9.5
|     Date: Sun, 02 Mar 2025 23:51:58 GMT
|     Content-Type: text/html; charset=utf-8
|     Content-Length: 719
|     Vary: Cookie
|     Connection: close
|     <!DOCTYPE html>
|     <html lang="en">
|     <head>
|     <meta charset="UTF-8">
|     <meta name="viewport" content="width=device-width, initial-scale=1.0">
|     <title>Chemistry - Home</title>
|     <link rel="stylesheet" href="/static/styles.css">
|     </head>
|     <body>
|     <div class="container">
|     class="title">Chemistry CIF Analyzer</h1>
|     <p>Welcome to the Chemistry CIF Analyzer. This tool allows you to upload a CIF (Crystallographic Information File) and analyze the structural data contained within.</p>
|     <div class="buttons">
|     <center><a href="/login" class="btn">Login</a>
|     href="/register" class="btn">Register</a></center>
|     </div>
|     </div>
|     </body>
|   RTSPRequest: 
|     <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
|     "http://www.w3.org/TR/html4/strict.dtd">
|     <html>
|     <head>
|     <meta http-equiv="Content-Type" content="text/html;charset=utf-8">
|     <title>Error response</title>
|     </head>
|     <body>
|     <h1>Error response</h1>
|     <p>Error code: 400</p>
|     <p>Message: Bad request version ('RTSP/1.0').</p>
|     <p>Error code explanation: HTTPStatus.BAD_REQUEST - Bad request syntax or unsupported method.</p>
|     </body>
|_    </html>

```

### Page view

![image.png](assets/chemistry/image.png)

Downloading example of cif file and open it 

![image.png](assets/chemistry/image%201.png)

Search for how to exploit with cif file 

[https://github.com/materialsproject/pymatgen/security/advisories/GHSA-vgv8-5cpj-qj2f](https://github.com/materialsproject/pymatgen/security/advisories/GHSA-vgv8-5cpj-qj2f) 

![image.png](assets/chemistry/image%202.png)

This command exploits an injection vulnerability in a CIF (Crystallographic Information File) metadata field, specifically `_space_group_magn.transform_BNS_Pp_abc`, to execute arbitrary Python code. It leverages advanced object manipulation to access Python's internal classes and invoke `os.system()`, executing a system command. The command spawns a reverse shell (`sh -i`) that redirects input and output to the attacker's machine at IP `10.10.14.141` on port `4444`, granting remote control over the compromised system. This technique is used when a CIF field is injectable, allowing us to achieve remote code execution and obtain an interactive shell on the target system.

## Exploitation

Now we put the code in our file .cif and add a reverse shell command 

![image.png](assets/chemistry/image%203.png)

we upload the file

![image.png](assets/chemistry/image%204.png)

We start our listening 

![image.png](assets/chemistry/image%205.png)

Click the view button and get a shell

![image.png](assets/chemistry/image%206.png)

enumerate directory and find database.db

![image.png](assets/chemistry/image%207.png)

Downloading database.db in my PC

![image.png](assets/chemistry/image%208.png)

![image.png](assets/chemistry/image%209.png)

Now, I open database.db and find users with theirs hash 

![image.png](assets/chemistry/image%2010.png)

I crack rosa hash with hashes.com

 

![image.png](assets/chemistry/image%2011.png)

## Post-Exploitation

Connect by SSH with rosa and get user.txt

![image.png](assets/chemistry/image%2012.png)

After finding a service running on port 8080, I start collecting information about the server. In the process, I discover that the server is using aiohttp/3.9.1 and begin looking for known vulnerabilities associated with this version.

![image.png](assets/chemistry/image%2013.png)

Search for aiohttp vulnerability

CVE-2024-23334 is a Local File Inclusion (LFI) and Path Traversal vulnerability in the aiohttp library, a well-known asynchronous HTTP framework for Python. This vulnerability is caused by the way aiohttp library processes requests for static resources, allowing clients to exploit improper sanitization when using path traversal techniques to request files.

![image.png](assets/chemistry/image%2014.png)

Thanks  you for reading 

R06U3
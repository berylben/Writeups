---
description: TRYHACKME
---

# NAX

Introduction

Identify the critical security flaw in the most powerful and trusted network monitoring software on the market, that allows an user authenticated execute remote code execution





I started with a simple nmap scan and found several ports open&#x20;

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-29 103332.png" alt=""><figcaption></figcaption></figure>

Visiting port 80 it appears to have elements of a periodic table

```
Ag - Hg - Ta - Sb - Po - Pd - Hg - Pt - Lr
```

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-29 110235.png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th valign="middle">Symbol</th><th>Element number</th><th>ASCII</th></tr></thead><tbody><tr><td valign="middle">Ag</td><td>47</td><td>/</td></tr><tr><td valign="middle">Hg</td><td>80</td><td>P</td></tr><tr><td valign="middle">Ta</td><td>73</td><td>I</td></tr><tr><td valign="middle">Sb</td><td>51</td><td>3</td></tr><tr><td valign="middle">Po</td><td>84</td><td>T</td></tr><tr><td valign="middle">Pd</td><td>46</td><td>.</td></tr><tr><td valign="middle">Hg</td><td>80</td><td>P</td></tr><tr><td valign="middle">Pt</td><td>78</td><td>N</td></tr><tr><td valign="middle">Lr</td><td>103</td><td>g</td></tr></tbody></table>

The ascii decodes to `/PI3T.PNg` which is a directory. Visiting the directory , this is what I saw:

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-29 114647.png" alt=""><figcaption></figcaption></figure>

Downloadin the image and using the exiftool to check for metadata we had the author as Piet Mondrian&#x20;

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-29 115418.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-29 115220.png" alt=""><figcaption></figcaption></figure>

Using gobuster i found some sites:

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-30 071134.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-30 083511.png" alt=""><figcaption></figcaption></figure>

Visiting the /nagios page it requires some credentials

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-30 085508.png" alt=""><figcaption></figcaption></figure>

Visiting /index.php it directed me Nagios Xi page

<figure><img src="../../.gitbook/assets/Screenshot 2025-10-30 071308.png" alt=""><figcaption></figcaption></figure>

> [Piet](http://en.wikipedia.org/wiki/Piet_\(programming_language\)) is a graphical programming language designed by [David Morgan-Mar](http://en.wikipedia.org/wiki/David_Morgan-Mar)

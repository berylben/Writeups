---
description: TRYHACKME
---

# Wonderland

Fall down the rabbit hole and enter wonderland.

<figure><img src="../../.gitbook/assets/wonder0.jpeg" alt=""><figcaption></figcaption></figure>

The challenge requires us to find two flags, user.txt and root.xt. Lets get into it....



The first step is reconnaissance and to find the open ports is ran nmap which gave me port 22 which ran ssh and port 80 which run http.&#x20;

<figure><img src="../../.gitbook/assets/wonder1.png" alt=""><figcaption></figcaption></figure>

Visiting port 80, this is what i saw

<figure><img src="../../.gitbook/assets/wonder2.png" alt=""><figcaption></figcaption></figure>

There was nothing much even in the source code. So ia decided to enumerate directories using gobuster, but i only found two pages and i was not patient enough to wait for others to show

<figure><img src="../../.gitbook/assets/wonder6.png" alt=""><figcaption></figcaption></figure>

Visiting /img directory it has three images  on eof them was white rabbit which was named as the hint in our landing page which was " follow the white rabbit" and the image was similar to the one in the landing page.&#x20;

<figure><img src="../../.gitbook/assets/wonder000.png" alt=""><figcaption></figcaption></figure>

Decided to download the image and see what it had

<figure><img src="../../.gitbook/assets/wonder00.png" alt=""><figcaption></figcaption></figure>

The image had a hidden file hint .txt which gave us the hint follow rabbit which appeared a s directory to be followed

<figure><img src="../../.gitbook/assets/wonderr.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/wonderrr.png" alt=""><figcaption></figcaption></figure>

The poem directory had nothing much either. i decided to use dibuster gui since it is faster that gobuster. I found several directories

<figure><img src="../../.gitbook/assets/wonder3.png" alt=""><figcaption></figcaption></figure>

The tree version&#x20;

<figure><img src="../../.gitbook/assets/wonder5.png" alt=""><figcaption></figcaption></figure>

The /r/

<figure><img src="../../.gitbook/assets/wonder7.png" alt=""><figcaption></figcaption></figure>

The /r/a/

<figure><img src="../../.gitbook/assets/wonder8.png" alt=""><figcaption></figcaption></figure>

the /r/a/b/

<figure><img src="../../.gitbook/assets/wonder9.png" alt=""><figcaption></figcaption></figure>

The /r/a/b/b/

<figure><img src="../../.gitbook/assets/wonder10.png" alt=""><figcaption></figcaption></figure>

The /r/a/b/b/i/

<figure><img src="../../.gitbook/assets/wonder11.png" alt=""><figcaption></figcaption></figure>

the /r/a/b/b/i/t/

<figure><img src="../../.gitbook/assets/wonder12.png" alt=""><figcaption></figcaption></figure>

Notice how the keep going message is not here. Inpecting the page i found a name and password that appeared to be useful for our ssh login.

<figure><img src="../../.gitbook/assets/wonder13.png" alt=""><figcaption></figcaption></figure>

&#x20;The credentials successfuly loged in as alice

<figure><img src="../../.gitbook/assets/wonder14.png" alt=""><figcaption></figcaption></figure>

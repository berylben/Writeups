---
description: TRYHACKME
---

# Neighbour

Check out our new cloud service, Authentication Anywhere. Can you find other user's secrets?

<figure><img src="../../.gitbook/assets/neighbour1.png" alt=""><figcaption></figcaption></figure>

We start with a simple nmap scan to find open ports

<figure><img src="../../.gitbook/assets/neighbour2.png" alt=""><figcaption></figcaption></figure>

Visiting the http:// we find a simple login page .Since no credentials are provided, the first step is to check the HTML source code of the page.

<figure><img src="../../.gitbook/assets/neighbour3.png" alt=""><figcaption></figcaption></figure>

The source code reveals a "user=admin" exists, it also gives us the username and password of the currentlogin page.

<figure><img src="../../.gitbook/assets/neigh4.png" alt=""><figcaption></figcaption></figure>

The credential log in a guest user

<figure><img src="../../.gitbook/assets/neigh55.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/neigh5.png" alt=""><figcaption></figcaption></figure>



The url shous we have lohhed in a s user and we can attempt IDOR , hanging user to admin we are granted access&#x20;

<figure><img src="../../.gitbook/assets/neigh7.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/neigh8.png" alt=""><figcaption></figcaption></figure>

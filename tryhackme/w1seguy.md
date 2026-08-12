---
description: Easy | Crypto |
hidden: true
---

# W1seGuy

A w1se guy 0nce said, the answer is usually as plain as day

<figure><img src="../.gitbook/assets/wise1.png" alt=""><figcaption></figcaption></figure>

>

The challenge has a Python file attached to it.  The Python code encrypts the fake flag using a random 5-character key via XOR encryption. It then sends the encrypted text and challenges one to guess or crack the key. If a correct key is provided, it rewards one with the real secret flag.

{% hint style="info" %}
The server is listening on port 1337 via. You can connect to it using Netcat or any other tool you prefer.
{% endhint %}

Since we had a hint about the listening port , we run the file and listen on port 1337. We get the first flag but we need to decode and find the key. Using CyberChef

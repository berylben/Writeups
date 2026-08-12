---
description: Very Easy | web | Challenge
---

# Flag command

**Scenario**

Embark on the "Dimensional Escape Quest" where you wake up in a mysterious forest maze that's not quite of this world. Navigate singing squirrels, mischievous nymphs, and grumpy wizards in a whimsical labyrinth that may lead to otherworldly surprises. Will you conquer the enchanted maze or find yourself lost in a different dimension of magical challenges? The journey unfolds in this mystical escape!

***

**Introduction**

Visibility is a mere illusion in the world of cybersecurity. The objective of this challenge is to use the developers' tools to find the hidden secret that will bypass the gatekeeper and reveal the flag.

The first step was visiting the site, which had an introduction and a prompt

<figure><img src="../.gitbook/assets/flag1.png" alt=""><figcaption></figcaption></figure>

The options provided were a rabbit hole that led to nothing but a dead end. By utilizing the Developer Tools, I shifted my focus to the Network tab to monitor the live conversation between the client and the server. This proved to be a critical move, as network traffic often leaks significantly more information than the static source code. While the front-end scripts provided a basic roadmap, the raw server responses contained the actual data and hidden details that were never meant to be rendered on the UI, ultimately leading me to the hidden secret:

```
Blip-blop, in a pickle with a hiccup! Shmiggity-shmack
```

<figure><img src="../.gitbook/assets/flag2.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/flag3.png" alt=""><figcaption></figcaption></figure>

I restarted the game and keyed in the secret, immediately got the flag

<figure><img src="../.gitbook/assets/flag_it.png" alt=""><figcaption></figcaption></figure>

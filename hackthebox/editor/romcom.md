---
description: Very Easy | DFIR | Sherlock
---

# RomCom





### Scenario

> Susan works at the Research Lab in Forela International Hospital. A Microsoft Defender alert was received from her computer, and she also mentioned that while extracting a document from the received file, she received tons of errors, but the document opened just fine. According to the latest threat intel feeds, WinRAR is being exploited in the wild to gain initial access into networks, and WinRAR is one of the Software programs the staff uses. You are a threat intelligence analyst with some background in DFIR. You have been provided a lightweight triage image to kick off the investigation while the SOC team sweeps the environment to find other attack indicators.







### Tasks

* What is the CVE assigned to the WinRAR vulnerability exploited by the RomCom threat group in 2025?

To find the CVE i used google&#x20;

<figure><img src="../../.gitbook/assets/ROMCOM.png" alt=""><figcaption></figcaption></figure>

***

* What is the nature of this vulnerability?

To find more details about the cve i used Nist

<figure><img src="../../.gitbook/assets/PATH.png" alt=""><figcaption></figcaption></figure>

`Path traversal`

***

* What is the name of the archive file under Susan's documents folder that exploits the vulnerability upon opening the archive file?



`Pathology-Department-Research-Records.rar`

***

* When was the archive file created on the disk?



`2025-09-02 08:13:50`

***

* When was the archive file opened?



`2025-09-02 08:14:04`

***

* What is the name of the decoy document extracted from the archive file, meant to appear legitimate and distract the user?



`Genotyping_Results_B57_Positive.pdf`

***

* What is the name and path of the actual backdoor executable dropped by the archive file?



`C:\Users\Susan\Appdata\Local\ApbxHelper.exe`

***

* The exploit also drops a file to facilitate the persistence and execution of the backdoor. What is the path and name of this file?



`C:\Users\Susan\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Display`\
`Settings.lnk`

***

* What is the associated MITRE Technique ID discussed in the previous question?



T1547.009

***

* When was the decoy document opened by the end user, thinking it to be a legitimate document?




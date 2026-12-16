---
title: "IdealDiode"
github: "https://github.com/opilitethesmartdev/idealdiode"
description: "Simple Ideal Diode based on MOSFETs and a comparator"
created_at: "2026-10-18"
total_time: "10h 30m"
---

# October 18, 2026: Designed Ideal Diode PCB
<!-- fabricate:entry 627 -->

!! DISCLAIMER !!
For some reason, i chose journal instead of lapse tracking, but i always make lapses, so hopefulyl it'll be alright.
Lapse link: https://lapse.hackclub.com/timelapse/HqBTf7VsXuRH
-- DISCLAIMER DONE --

I actually first made the design in my other project, PowerSourceArbitrator, adn only made this because i wanted some of them as discrete components, please take a look there:
https://fabricate.hackclub.com/projects/425

The PCB itself wasn't that hard, it was basically just placing the parts and routing them - but i do hope i got the schematics right:
![](https://fabricate.hackclub-assets.com/c25c3b173be5932132cac2474f1929f56347c3dfc668bbac5cdf7f0e203c3bd2/image-png/image.png)
Then the routing:
![](https://fabricate.hackclub-assets.com/2b2506fd0b03e6f8418dba7aa9da70d79ca752da211ae4c0d8852fe3c51c1461/image-png/image.png)
I tried to make the board as small as possible (because i'd be using it on breadboards), but i think it worked out fine.
I also panelized it (because i want a lot of them):
![](https://fabricate.hackclub-assets.com/24e3b31790b28c4d2ebf8e671e5878668217bc749f7dd4544dc4495a343f1453/image-png/image.png)
(jk, thats a mess)
![](https://fabricate.hackclub-assets.com/fb1bb310a37b545740ae2f27b34e4f97576c8befc354b0a539cca97628e4ccbd/image-png/image.png)
Anyways, i'll check what else i need to do then submit it for review!

**Total time spent: 2h**

# October 18, 2026 (entry 2): Prepared for submission
<!-- fabricate:entry 638 -->

So, I prepared the project for submission!

Lapse link: https://lapse.hackclub.com/timelapse/w9MwiGvONKC0

I followed the submission guide, and did all the steps:
- the BOM, which ended up to be 7$ for a panel of 10 boards (yipee)
- the README, describing the project, and it also has a link to the Falstad simulation i used to design the schematic. Anyways, here is the 3d render:
![](https://fabricate.hackclub-assets.com/86aa8458e9c52ffb09c9409140e77bfd5f8f15a94f2083ddae0c3d194f346c3b/image-png/image.png)

(I hope i can get PCBA on everything except the pins, bc uh idk if it'll be nice to hand solder such small SMDs)
Anyways, I hope it works (it would be my first ever ship in this whole org)
:D

**Total time spent: 54m**

# October 19, 2026: Prepared for PCBA
<!-- fabricate:entry 697 -->

Lapse link: https://lapse.hackclub.com/timelapse/Gbnmnvr_Dl3C

I prepared the diode for production. I first reduced the panelling from 10 pieces to 2, given the minimum order quantity is 5, and i dont really need 50 ideal diodes (and it'd be expensive af).

But i also had to quickly reroute the PCB, because JLCPCB only had one sided assembly (at least i couldnt find double sided).
I managed to get it to fit, but idk whether itll work:
![](https://fabricate.hackclub-assets.com/0bc7fb827b8f078110b32649465af9d7e047857853469a7154c1121d18c97032/image-png/image.png)
![](https://fabricate.hackclub-assets.com/e8559967e7ba4b8c58830a750eb7f205ffb696fef04c96c23ff7a5a567b34a52/image-png/image.png)
I also removed the pins from the board because i'll be soldering them by hand - there is this secret technique i found for soldering singular pins that happen to be in the 2.54mm pitch setup (just take a pin header with ALL the pins that would fit, then just take out the pins that you dont have a hole for)
Anyways, i'll see whether i can get the PCBA process done, then i'll ship it

Last thing:
![](https://fabricate.hackclub-assets.com/90327fb05314edd951cdbfcc3feac3e4b6b66467f741f54c2e0089d11ed46293/image-png/image.png)

**Total time spent: 2h**

# October 22, 2026: Fixed project issues
<!-- fabricate:entry 1032 -->

Following the guides from the reviewer, i adjusted the netlabels to be ... a bit more readable:
![](https://fabricate.hackclub-assets.com/6e8d416518d346fd9c9d5496c629abd1f7906c26e44446c292fe15d202be0526/image-png/image.png)
I also ensured the changes propagated into the PCB:
![](https://fabricate.hackclub-assets.com/290a144631e4f9e370faccb970b2e9ae30e7ff24eff32d4b0c2fd2ca8f5fd982/image-png/image.png)
And made sure to put everything neatly into its folder.

I also updated the falstad simulation to be a bit more readable (and less space-optimized):
![](https://fabricate.hackclub-assets.com/1eb5e8bf4529b446eb56ac43011c5e82adb2e130b08dae322a6b49a1f7b621e0/image-png/image.png)
[Use this because falstad's link shortener seems to be down due to PHP's vulnerability](https://www.falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIiSeATAVQOx0DM2AHFQGwCcndqIARoiLZUAB0EIALI1QA3CENQBbTEICmAWiQoAfACgoUYAHcoAD0RN2UFpJZQrNliNg4EAen2HgAYQD2SqIAhhBBaH7QFgjskthOcTFxLEjsqPDIHl5GplFEdNZ0NFCJDjRpbp4GRgAm5pbs9oVx+fbsheUILkp+iNVqMEEArgA2aJlVwLW5+aVxedZtVB1dPQh9AyNjld45iHbNRURIVLPL4zt1CM4HSTGnrp3n2ZclTcVEBWUPItvPUXTYSSzBwNe7pH5ZYAAc0ujhYzgcjGsLE4qW+T2ASiUUAAdkpEABBAAKzgActgqKSAGJnKCyNA4XDsEhQfhqSySVAYCQoKDVDAATzcrOqFFQ-AZjyg3NFGV+wBgsMBNkYJzhqtp3UJJOw5MpNPluyudzothsJq+4IxRoajSKAKBTTOhsuRzVh0kjstFUhRs9dri+zBPomftVwP9wceLqikbecdszshMNjdnNQMj8JcVvlkT2adNGbTLA16KgCikGIAMgBRAAil0z4czMU1q3WQ1GGmGamqfArvJAUOFAmFSn45E6+BQ8oASpdOMdgZxPVGUqhjFaoEogmZZIooJBFPKMJcWBa4ov3dnhaIxfLaw2ouegSWTi-023ev1O2hu73+zFKAhxHCQugnRlsBnSE82NR0zQ-N9aQrTl5RTRBELuRDnCTCZ5yiRgzTeRgiGvDp1ygTcx13fcEBZI86IxU8CKIoppDIss7zlSEsVxfEEDrABZIlmG4KtaXpIC2UQGRpR5VB+SFKV+FlXkJWFGV70hRUokWBxSOKQo12UVYhJE7AxOtV0Zj0ohOBOZk0RzX1YVBPS6AMxzcIuf5PI+YpWHeJyQx8xB2ECxyoDshyPm8v4woi-zwsaBo4pMF4jI8hzMtS9EYzCnLGiREEWDSo1HBaRFkQo5yJlgyLKteXKtwHQgrN0-zGsKsqXliEqApS0q8pg3qkgIYoqFfAhkIoNr8uiPrkgWRbpuG0MXkmmxxuSrab2jFzdMC64BpKnrdMWlJinhGwapC+LomuparvsJC1tCh6XvDB0VSWN77vYTaswmoErzOsLNqvKLV1Bv70tyaGlyIVcnVho15mBJGvT2iF1o65EEUimHavewml2Oom7rhjDxsh46UeJ+66ftUF6ZDYB3HACB9CAA)

Also, i decided i would *NOT* do PCBA and instead (try) to hand solder it, because taxes alone cost 14$:
![](https://fabricate.hackclub-assets.com/dfae32a81e8bce41125c5d9d492ee7295e072bc577da015adc62281369fc57f1/image-png/image.png)
fahhhh
Well then, off we go.
(I'll put the PCBA prices for now, but i'll be resubmitting with the new prices)

**Total time spent: 30m**

# November 9, 2026: Redid the PCB with DIP parts
<!-- fabricate:entry 2480 -->

Lapse link: https://lapse.hackclub.com/timelapse/5dsxloSrDl5w
So, the first design came in, and it's alright:
![](https://fabricate.hackclub-assets.com/fff223519a6ad8a1a14e14cbd38636f78af79bd96fe861d2b274288aa61076aa/image-jpeg/20261105_141642%20%281%29.jpg)
![](https://fabricate.hackclub-assets.com/67385e35ae2313b4d48b687849a5ee1a32bba4c9b2c1d66d57a369abe7e9c77f/image-jpeg/20261105_141657%20%281%29.jpg)
But, as we have seen, i do NOT have the components (because EU tariffs are I N S A N E)
So, i quickly redid the PCB, and replaced all components (except for the MOSFETs, those i were able to source) with DIP parts:
![](https://fabricate.hackclub-assets.com/94a18cbb348cf3b0e6b1b253dd929ac750d8717938139383dc69cef050ab602d/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d171bbdd176335c610a1e825045b458c6ec22020243b620597e732c2fc4a07b5/image-png/image.png)
![](https://fabricate.hackclub-assets.com/cd0e6a3c94e7f1ed3ca3e445b8d8a8c2923abb9a6543a7aa01e042e649bfba0a/image-png/image.png)
It is quite a bit bigger, but that's how life is.
Anyways, i'll use the remaining budget to have the new PCB manufactured (since i alr have the parts i need), and let's hope it works

**Total time spent: 36m**

# November 9, 2026 (entry 2): Optimization and manufacturing prep
<!-- fabricate:entry 2481 -->

I took like 10 minutes to quickly optimize the design to save space:
![](https://fabricate.hackclub-assets.com/70b731c731ee5f218ddca645571d186222297ce6d18a3f2a34355cae14d8dd6f/image-png/image.png)
![](https://fabricate.hackclub-assets.com/f28b019df629ce9944f9dbc3b5241722922499ea87dce3e9003ed71c33381905/image-png/image.png)
![](https://fabricate.hackclub-assets.com/47e7f6cb88249ec2cbb8d5c3b8a9b669025c4f7869e0fcb5aba01dc1a3979052/image-png/image.png)
And prepared the design for manufacturing at JLCPCB:
![](https://fabricate.hackclub-assets.com/3f963974dfe32b395255050ab7386c5b5d882a1678901fc696bc5803d1dbf8a0/image-png/image.png)
It luckily JUST FITS in the 19$ i have left from the grant:
![](https://fabricate.hackclub-assets.com/46389301e975698fd72b702ab55f38f194aee756595bbd78619155ef74325717/image-png/image.png)
So let's see how it goes!

**Total time spent: 18m**

# December 16, 2026: Built the PCBs
<!-- fabricate:entry 6554 -->

Recap from ... quite a while back, I got the PCBs:
![](https://fabricate.hackclub-assets.com/974b783da460c3a14ffd2c9ee94fcfacb54c1b54c3a316acb1127accb490d4da/image-png/image.png)![](https://fabricate.hackclub-assets.com/5235e395625419b8b8d402b5409a16c43263d0894ad40fa5a60103c6a50215ea/image-png/image.png)
So i quickly soldered them:
![](https://fabricate.hackclub-assets.com/13d03bbf9180f22ac20ccd725614addf988dd0950fa5f73fc5bbfa797f3ab4f5/image-png/image.png)
And got to testing. 
![](https://fabricate.hackclub-assets.com/6ce66f799eb505b9d9c2899f88fc25eb6d9b4b8397b6e8d90f384972925c88e2/image-png/image.png)
However .... it does not work 🥳😭🥀
It does not work because silly me forgot that the pull down resistors, alongside the open mosfet, are, in fact, a valid electrical path, and given electricity is electricity, it simply took that path, past the P-MOS, past the entire setup 😭
Anyways .... i'll be on the hunt for new ideas then ... i asked in the Slack, and i *guess* i'll be transferring some of my credits for a new PCB grant 🥀

**Total time spent: 42m**

# December 16, 2026 (entry 2): Explored new ideas
<!-- fabricate:entry 6568 -->

So given it doesnt work, i went back to Falstad to maybe figure out a better idea ....
Especially since i recently noticed my gutting arduino board:
![](https://fabricate.hackclub-assets.com/850a1e3d436fa1b2eb24c0b3126d88c767eee8d57d67e8b0675b13536fcb2d4a/image-png/image.png)
And notice that little small SOP8 package?
This one:
![](https://fabricate.hackclub-assets.com/54f941734e38fb96a2c857ce20bad333690f4d1705235f74e270bd4a691b005b/image-png/image.png)
Look at what it says: L ... M .... 3 .... 5 .... 8
An LM358. And hmmmmmm, i wonder what that is ....
![](https://fabricate.hackclub-assets.com/9c109cbf3fce8ffc01fafd2429eca3ad2565e05af19c0620ffe68943aac48753/image-png/image.png)
Look at that: it's an Operational Amplifier! It's basically the same thing as a comparator.
Meaning, i get to use that, and possibly back in my teeny tiny package (Well the other components might still have to be big and stuff).
But anyways, with that in mind, i got to work:
https://lapse.hackclub.com/timelapse/9tFG6AYUdQvA
And after about three hours of experimenting, i ended up with this:
![](https://fabricate.hackclub-assets.com/3bd9ea9a74fbe9d2c2ccb8efc103558072dd9823abafe9e4797dcb8c06b34956/image-png/image.png)
It's basically an opamp directly connected to a P-MOS (idk why i made it so complicated back then)
I do get about 0.7V reverse leak ... might want to look into it. I'm thinking of putting this through LTSpice, to make sure it works this time ...
GGs

**Total time spent: 3h 30m**

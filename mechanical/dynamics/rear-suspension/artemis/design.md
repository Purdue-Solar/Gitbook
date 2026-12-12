---
description: >-
  in progress - Design considerations from both early Artemis and post FSGP
  Artemis
---

# Design

design

* was going to be double wishbone for a hot minute, then swapped for a number of reasons
  * hard to get wishbones wide to distribute load
  * annoying to tune, have to control toe
  * more components more money
* see design reviews

results from fsgp 26

* not really suspension's fault, but overweightness means more than 100 kg on rear wheel which is carbon and rated for 100 kg; swapped to a bigass aluminum one from michigan state's team, homemade and quite heavy and don't know the specs for it
* extra weight makes trailing arm flex, and flexing means the stiffness is not enough!! have to redesign for this year because it is failing FEA :)

other ideas

* considered splitting trailing arm into two sections to improve manufacturability but decided against it
  * one piece still perfectly manufacturable anyways
  * multi-part FEA is more complicated to run
  * single part likely to be stronger anyways since there isn't a bracket in the middle
  * outer arm too skinny
 
<img width="982" height="546" alt="image" src="https://github.com/user-attachments/assets/35672771-f7e1-4f28-b3c8-168b17e09f9e" />


* also considered different connection points for the outer and main arm but worried they weren't going to be stable enough

<img width="372" height="390" alt="image" src="https://github.com/user-attachments/assets/e3a7345c-d611-4124-a881-1953424c3170" />





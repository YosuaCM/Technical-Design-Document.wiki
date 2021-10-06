### Technical Design Document
### [Incremental Game]


### Content version history
| Time      | Version |  Author  |  Changes  |
| ----------- | ----------- | ----------- | ----------- |
| 09-09-2021      | 0.0      |  Yosua  |  Initial Document  |
| 30-09-2021   | 0.1        |  Yosua  |  Penambahan fitur : save/load in local and save/load in cloud with firebase  |


### Table of Content
Template Version history1

Content version history2

Table of Content3

1Introduction4

2Technical Overview4

2.1Target System Requirements4

2.2Tools Used4

  2.3Engines & Middleware5
  
  2.4File Format5
  
  2.5Technical Code5

3Technical Feature5

3.1Feature A5

3.2Feature B6

3.3Feature C7

4Technical Design6

4.1System Architecture6

4.2Class Diagram7

4.3Database Diagram8

5Administrative Data8

5.1Server8

5.2Database8

5.3Other8

6Reusable Codes8

6.1FB Module8

6.2Blablabla Module9

7.Other Notes9



##1. Introduction

Incremental Game adalah sebuah casual game dimana player diharuskan mentap-tap atau menclick untuk mendapatkan coin.

#1.1 Purpose & Objective

Incremental Game ini ditargetkan untuk Player casual terutama orang yang ingin mengisi waktu luang di sela-sela aktifitas berat para Player walaupun sedikit untuk menghibur diri.
Target utama dari game ini adalah mendapatkan coin sebanyak banyaknya. Pemain hanya mentap-taping pada layar dengan tap area yang telah disediakan untuk mengupgrade resource coin yang lebih banyak lagi, juga mendapat coin dalam keadaan idle,dan akan mendapat beberapa achievement.

#1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur seperti berikut:
• Dapat men-tap dimanapun untuk mendapatkan coin
• Resource yang dapat diunlock untuk mendapatkan coin yang lebih banyak
• Adanya Auto collect coin
• Save/Load secara Local
• Save/Load secara Cloud


##2 Technical Overview

#2.1 Target System Requirements

Platform/OS: Android 4.1 API level 16

RAM: 512MB

#2.2 Tools Used

| Users     | Tool |  Use  |
| ----------- | ----------- | ----------- |
| Prog      | Unity     |  Ver 2018.3.3f1  |
|    |         |   |

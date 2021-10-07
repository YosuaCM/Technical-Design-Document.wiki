# Technical Design Document
# [Incremental Game]


# Content version history
| Time      | Version |  Author  |  Changes  |
| ----------- | ----------- | ----------- | ----------- |
| 09-09-2021      | 0.0      |  Yosua  |  Initial Document  |
| 30-09-2021   | 0.1        |  Yosua  |  Penambahan fitur : save/load in local and save/load in cloud with firebase  |


# Table of Content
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



## 1. Introduction

Incremental Game adalah sebuah casual game dimana player diharuskan mentap-tap atau menclick untuk mendapatkan coin.

### 1.1 Purpose & Objective

Incremental Game ini ditargetkan untuk Player casual terutama orang yang ingin mengisi waktu luang di sela-sela aktifitas berat para Player walaupun sedikit untuk menghibur diri.
Target utama dari game ini adalah mendapatkan coin sebanyak banyaknya. Pemain hanya mentap-taping pada layar dengan tap area yang telah disediakan untuk mengupgrade resource coin yang lebih banyak lagi, juga mendapat coin dalam keadaan idle,dan akan mendapat beberapa achievement.

### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur seperti berikut:
• Dapat men-tap dimanapun untuk mendapatkan coin
• Resource yang dapat diunlock untuk mendapatkan coin yang lebih banyak
• Adanya Auto collect coin
• Save/Load secara Local
• Save/Load secara Cloud


## 2 Technical Overview

### 2.1 Target System Requirements

Platform/OS: Android 4.1 API level 16

RAM: 512MB

### 2.2 Tools Used

| Users     | Tool |  Use  |
| ----------- | ----------- | ----------- |
| Prog      | Unity     |  Ver 2018.3.3f1  |
|    |         |   |

### 2.3 Engines & Middleware

Incremental Game akan dibuat menggunakan Unity2D game engine.

### 2.4 File Format
|      |  |    |
| ----------- | ----------- | ----------- |
| Assets      |   .png     |  Image used in game  |
|  Code script  |  .cs       |  Game Script  |


### 2.5	Technical Code
2.5.1	Technical specification
|      |  |    
| ----------- | ----------- |
| Platform: | Android Mobile |
| Programming language:      | C#  |

## 3 Technical Feature

### 3.1 Tap To Collect Gold

Player dapat men-tap icon coin pada layar untuk mendapatkan gold. Jumlah gold yang didapatkan ketika men-tap adalah total output dari resource yang sudah di unlock. 

3.1.1 Implementation 1 – make tap area

Membuat sebuah game object yaitu tap area yang melingkupi seluruh area agar player dapat mentap untuk mendapatkan gold

3.1.2 Selected Implementation

Dengan menggunakan tap area yang melingkupi seluruh area player dapat men-tap seluruh daerah dimana saja agar pemain lebih flexible dalam mendapatkan coin (tidak harus men-tap gambar coin saja).

### 3.2 Resources Coins

Player dapat mengupgrade level resources dan mendapatkan coin yang lebih banyak 

3.2.1 Implementation 1 – make resource level and total gold we got

Membuat beberapa game object untuk resource beserta levelnya dan menambah beberapa script untuk gold yang didapatkan akan ditambah dengan gold awal ketika unlock resource

3.2.2	Selected Implementation

Dengan menggunakan unlock resource player akan mendapatkan banyak gold tambahan saat mereka men-tap taping

### 3.3 Auto Collect Coins

Player mendapatkan coin walau tidak melakukan tapingan atau bersifat idle

3.3.1	Implementation 1 – Script Auto Collect

Membuat script yang berfungsi menambahkan coin yang didapatkan tanpa melakukan taping dengan menambahkan idle coin dengan total coin.

3.3.2	Selected Implementation

Dengan menggunakan fitur auto collect coin ini player dapat melakukan idle game jika player sudah lelah men-taping layar handphone mereka dan mendapatkan passive income coin

## 4 Technical Design

### 4.1 Class Diagram

![Class Diagram](https://user-images.githubusercontent.com/90274542/136390551-99082de1-391b-4ffd-bc57-970d27233558.png)

### 4.2 Activity Diagram

![Activity Diagram](https://user-images.githubusercontent.com/90274542/136317938-bc5c5b2d-1e3d-4632-9f61-688814cda122.png)

## 5 Administrative Data

### 5.1 Server
|  Item   | Value |  Note  |
| ----------- | ----------- | ----------- |
| Host IP      |        |    |
|  Domain name  |         |    |
|  Username  |         |    |
|  Password  |         |    |

### 5.2 Database
|  Item   | Value |  Note  |
| ----------- | ----------- | ----------- |
| Host IP      |        |    |
|  Domain name  |         |    |
|  Server username  |         |    |
|  Sserver password  |         |    |
|  DB username  |         |    |
|  DB password  |         |    |

### 5.3 Other
|  Item   | Value |  Note  |
| ----------- | ----------- | ----------- |
| Google store account      |        |    |
|  Apple developer id  |         |    |
|  Username  |         |    |
|  Password  |         |    |

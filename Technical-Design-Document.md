Technical Design Document
***
Incremental Game
***


Content version history <br>

7 September 2021 ver0.1 Muhammad Rizki Alamsyah (Gameplay)<br>
20 November 2021 ver0.2 Muhammad Rizki Alamsyah (Firebase, Cloud save)<br>

## 1. Introduction
Incremental Game adalah video game yang memiliki alur permainan yang terdiri dari pemain atau player yang melakukan tindakan sederhana seperti mengklik suatu object berulangkali untuk menghasilkan uang di dalam game tersebut dimana uang tersebut dapat digunakan untuk meningkatkan objectnya atau benda lain di dalam game.

### 1.1 Purpose & Objective
Membuka dan meningkatkan penghasilan dari resource yang tersedia untuk mempercepat progress pendapatan player

### 1.2 Project Scope
* Tap Coin
* Upgrade Resource
* Unlock Resource
* Auto Collect /s
* Achievement
* Local Save data
* Cloud Save data
* Firebase Analytic

## 2. Technical Overview
### 2.1 Target System Requirements
* Platform: Android
* RAM: 512
### 2.2 Tool used
* Unity Ver.2018.3.3f1
* Android SDK
* Firebase
### 2.3 Engines & Middleware
Game ini dibuat menggunakan Game Engine Unity 2D dan menggunakan Firebase sebagai third party tools untuk menyimpan save game dan analytic
### 2.4 File Format
* .png : Image sprite
* .cs : Game script
* .prefab : Unity prefab
* .unity : Game scene
### 2.5 Technical Code
* Programming Language : C#
* Platform : Android

## 3. Technical Feature
### 3.1 Coin Tap
Terdapat Object coin yang sudah tersedia yang dapat ditap untuk menambahkan uang didalam game.
### 3.1.1 Tap Area
Tap area tersedia untuk dimana player nantinya akan ditekan player untuk menambah uang didalam game.
### 3.1.2 Tap Area Text
Tap area text ini akan menampilkan jumlah uang yang didapat saat player melakukan tap di area tap.
### 3.2 Unlock and Upgrade Resource
Didalam game ini terdapat fitur Resouce yang dimana fitur ini berguna untuk memberikan pendapatan pasif dan mempercepat pendapatan uang saat melakukan tap di area tap
### 3.2.1 Resource List
Resource list akan menampilkan daftar resource yang ada.
### 3.2.2 Resource Unlock and Upgare
Player harus terlebih dahulu membuka(unlock) resource terlebih dahulu dimana harga untuk unlocknya sudah ditetapkan dan player juga akan meningkatkan(upgrade) pada resource untuk mempercepat penghasilan uang yang didapat.
### 3.3 Auto Collect
Saat Player membuka dan meningkatkan resource player akan mendapatkan pendapatan pasif dimana player tidak perlu untuk melakukan tapping secara terus menerus.
### 3.4 Achievement
Saat Player membuka(unlock) pada resource player akan mendapatkan achievement telah membuka resource tersebut.
### 3.5 Local & Cloud Save
Saat memulai game, player akan dihadapkan untuk memilih tombol load game dari local storage atau cloud storage.
### 3.5.1 Local Save
Local save ini akan menyimpan jumlah uang didalam game player dan kondisi setiap resource. Local save akan dimuat saat game dijalankan.
### 3.5.2 Cloud Save
Cloud save ini akan diupload ke firebase storage menggunakan module firebase storage yang tersedia dimana nantinya player akan diberikan pilihan untuk load game dari local atau cloud save ini.
### 3.6 Firebase Analytic
Firebase analytic ini berfungsi untuk developer melakukan tracking pada aktivitas user.

## 4. Technical Design
### 4.1 Class diagram
[https://imgur.com/a/H7snO2Y]
### 4.2 Activity diagram
[https://imgur.com/a/3JtDgWs]
## Administrative Data
* Firebase Account : visuvius7@gmail.com (Firebase menggunakan email ini)
* Github : Muhammad Rizki Alamsyah (Repository owner)
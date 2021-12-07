# Setting Up evironment

## Download dan Install NodeJS
Download [node.js](https://nodejs.org/en/download/)
Pilih LTS dan pilih Operating system yang digunakan komputer atau laptop kalian.
Di sini saya menggunakan Windows.

![Node Download](https://cdn.discordapp.com/attachments/874561618401443850/910055118311931934/unknown.png)

Setelah di download jalankan setupnya

![step1](https://cdn.discordapp.com/attachments/874561618401443850/910055339364347925/unknown.png)

Centang “I Accept the terms in Lincense Agreement”
Lalu klik next

![step2](https://cdn.discordapp.com/attachments/874561618401443850/910055643182927912/unknown.png)

Pilih dimana anda ingin menyimpan filenya

![step3](https://cdn.discordapp.com/attachments/874561618401443850/910055787353735188/unknown.png)


Langsung Klik next saja

![step4](https://cdn.discordapp.com/attachments/874561618401443850/910055996108455956/unknown.png)

Centang lalu klik next
 
![step5](https://cdn.discordapp.com/attachments/874561618401443850/910056106154410024/unknown.png)


Klik Install lalu selesai
 
![step6](https://cdn.discordapp.com/attachments/874561618401443850/910056232298094642/unknown.png)



***

## Clone Repository


Clone VCPA repository and install require package
Disini saya menggunakan GitHub Desktop
Klik mouse kiri di tempat saya membuat kotak merah

![](https://cdn.discordapp.com/attachments/693734786052784158/910076479524724747/github1.jpg)

Lalu klik Add > Clone repository

![](https://cdn.discordapp.com/attachments/693734786052784158/910076705895485440/github2.jpg)

Lalu klik Clone setelah memilih VCPA (disini saya sudah pernah clone VCPA jadi saya memiliki folder Bernama VCPA yang sudah memiliki isi sehingga saya tidak bisa clone lagi). Pastikan juga kalian save repo VCPA difolder yang kalian tau (bukan file asal-asalan)

![](https://cdn.discordapp.com/attachments/693734786052784158/910077150168764456/github3.jpg)

Buka Command Prompt lalu pindah ke directory dimana kalian menyimpan file VCPA dengan menggunakan cd (change directory) lalu ketik npm install (contoh di gambar).

![](https://cdn.discordapp.com/attachments/693734786052784158/910077796531986442/install2.jpg)

***

## Setup to [Discord Developer](https://discord.com/developers/applications)
Buat file config.json untuk menyimpan macam-macam server id.
Config.json file berisikan
```json
{
	"token": "",
	"clientGuildId": "",
	"clientChannelId": "",
	"clientCommandAccessRoleId": ""
}
```
(tinggal di copas)

Sebelum itu untuk membuat link invite bot discord ke dalam server, bot memerlukan beberapa permission
![](https://cdn.discordapp.com/attachments/874561618401443850/917676972690276372/unknown.png)

> token = token bot

https://discord.com/developers/applications
pilih server > klik Bot > Token

![](https://cdn.discordapp.com/attachments/693734786052784158/910081059935363112/developerdiscord1.jpg)

> clientGuildid = Id discord server

Klik kanan di nama server > Copy ID

![](https://cdn.discordapp.com/attachments/693734786052784158/910081496696623165/id1.jpg)

> clientChannedId = id discord channel

klik kanan di channel bot > Copy ID

![](https://cdn.discordapp.com/attachments/693734786052784158/910081496696623165/id1.jpg)

> clientCommandAccessRoleld = id discord role

Server settings > Roles > klik kanan di role yang dipilih > Copy ID

![](https://cdn.discordapp.com/attachments/693734786052784158/910081505395634176/id3.jpg)

How to start the bot

Buka command prompt lalu gunakan command cd (change directory) untuk ke file VCPA seperti sebelumnya.

Lalu ketik

```
npm run build
npm start
```

lalu bot akan dimulai.





	






---
date: 2026-12-24T09:00:00+07:00
title: SQL Server Functions (String Functions)
group: SQL
sorts: 36
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "content description"
---

## General
Fungsi string adalah fungsi bawaan SQL untuk mengolah, memanipulasi, membersihkan, dan mengekstrak data berbentuk teks, seperti digunakan untuk mengukur panjang, mengubah huruf besar atau kecil, mencari dan mengganti substring, menghilangkan spasi, memisahkan dan menggabungkan, serta memformat output. Fungsi ini sering muncul pada saat pembersihan data, penguraian teks semi-terstruktur, dan pembuatan laporan yang mudah dibaca oleh manusia.

## Attribute
Dalam SQL Server String Functions terdapat beberapa functions, diantaranya:
---
| Functions | Description | Parameter | Description |
| --------- | ----------| ------------| ------------|
| ASCII | Mengembalikan nilai ASCII untuk karakter | character | Wajib. Karakter yang nilai ASCII-nya akan dikembalikan. Jika lebih dari satu karakter dimasukkan, hanya nilai untuk karakter pertama yang akan dikembalikan|
| CHAR| Mengembalikan karakter berdasarkan kode ASCII | code | Wajib. Kode angka ASCII untuk mengembalikan karakter untuk|
| CHARINDEX| Mengembalikan posisi substring dalam suatu string| substring <br> string <br> start| (substring) Wajib. Substring yang akan dicari untuk <br> (string) Wajib diisi. String yang akan dicari <br> (start) Opsional. Posisi tempat pencarian akan dimulai (jika Anda tidak ingin memulainya dari awal string). Posisi pertama dalam string adalah 1|
|CONCAT|Menggabungkan dua string atau lebih| string1, string2, string_n| Wajib. String yang akan digabungkan|
|Concat with +|Menggabungkan dua string atau lebih| string1 + string2 + string_n|Wajib. String yang akan digabungkan|
|CONCAT_WS| Menggabungkan dua string atau lebih dengan pemisah| separator <br> string1, string2, string_n| Diperlukan. Pemisah yang akan digunakan <br> Wajib. String yang akan digabungkan| 
|DATALENGTH|Mengembalikan jumlah byte yang digunakan untuk merepresentasikan suatu ekspresi|expression|Required. The data type to return the length for. If expression is NULL, it returns NULL|
|DIFFERENCE|Membandingkan dua nilai SOUNDEX, lalu mengembalikan nilai bilangan bulat|expression, expression|Wajib. Dua ekspresi yang akan dibandingkan. Bisa berupa konstanta, variabel, atau kolom|
|FORMAT|Memformat nilai dengan format yang ditentukan|value <br> format <br> culture|Wajib diisi. Nilai yang akan diformat <br> Wajib. Pola format <br> Optional. Specifies a culture (from SQL Server 2017)|
|LEFT|Mengambil sejumlah karakter dari suatu string (dimulai dari kiri)|string <br> number_of_chars|Wajib. String yang akan diekstrak dari <br> Wajib. Jumlah karakter yang akan diambil. Jika jumlah tersebut melebihi jumlah karakter dalam string, maka string tersebut akan dikembalikan|
|LEN|Mengembalikan length suatu string|string|Required. The string to return the length for. If string is NULL, it returns NULL|
|LOWER|Mengubah string menjadi huruf kecil|text|Wajib. String yang akan dikonversi|
|LTRIM|Menghapus spasi di awal string|string|Wajib. String yang akan dihilangkan spasi di bagian depannya|
|NCHAR|Mengembalikan karakter Unicode berdasarkan kode angka|number_code|Wajib. Kode angka dalam standar Unicode untuk mengembalikan karakter tersebut|
|PATINDEX|Mengembalikan posisi suatu pola dalam sebuah string|%pattern% <br> string|(%pattern%) Wajib. Pola yang akan dicari. Pola ini HARUS diapit oleh karakter %. Karakter pengganti (wildcard) lain juga dapat digunakan dalam pola tersebut, seperti: % - Mencocokkan rangkaian karakter apa pun dengan panjang berapa pun (termasuk panjang 0), _ - Mencocokkan satu karakter tunggal, [] - Mencocokkan karakter apa pun yang ada di dalam tanda kurung, contoh: [xyz], [^] - Mencocokkan karakter apa pun yang tidak ada di dalam tanda kurung, contoh: [^xyz] <br> (string) Wajib diisi. String yang akan dicari|
|QUOTENAME|Mengembalikan string Unicode dengan penambahan pembatas agar string tersebut menjadi pengidentifikasi yang dibatasi (delimited identifier) ​​yang sah untuk SQL Server|string <br> quote_char| (string) Wajib. Deretan data karakter Unicode. Dibatasi hingga 128 karakter <br> (quote_char) Opsional. String satu karakter yang digunakan sebagai pembatas (delimiter). Karakter ini bisa berupa tanda kutip tunggal ( ' ), kurung siku ( [] ), tanda kutip ganda ( " ), tanda kurung ( () ), tanda lebih besar dari atau lebih kecil dari ( >< ), kurung kurawal ( {} ), atau tanda backtick ( ` ). Jika `quote_char` tidak ditentukan, maka kurung siku akan digunakan|
|REPLACE|Mengganti semua kemunculan substring di dalam suatu string dengan substring baru|string <br> old_string <br> new_string|Wajib. String asli <br> Wajib. String yang akan diganti <br> Wajib. String pengganti yang baru|
|REPLICATE|Mengulang suatu string sebanyak jumlah tertentu|string <br> integer|Wajib. String yang akan diulang <br> Wajib. Jumlah pengulangan string tersebut|

## Example

Conain of example of code

###  code snipet 1

###  code snipet 2

###  code snipet 3

###  code snipet 4

###  code snipet 5

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2





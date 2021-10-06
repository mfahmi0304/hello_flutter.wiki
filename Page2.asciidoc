*Technical Design Document*

image:media/image1.png[Shape,width=612]**[Incremental Game]**

*Content version history*

[cols=",,,",]
|===
|*Time* |*Ver* |*Author* |*Changes/improvement*

|12-09-2021 |0.0 |Muhammad Fahmi Nur Aziz |Initial Document, Core
Gameplay

|03-10-2021 |0.1 |Muhammad Fahmi Nur Aziz |Penambahan Fitur: Save dan
Load data dari Local Storage & Cloud Firebase
|===

*Table of Content*

about:blank[[.underline]#Template Version history1#]

about:blank[[.underline]#Content version history2#]

about:blank[[.underline]#Table of Content3#]

about:blank[[.underline]#1Introduction4#]

about:blank[[.underline]#2Technical Overview4#]

____
about:blank[[.underline]#2.1Target System Requirements4#]

about:blank[[.underline]#2.2Tools Used4#]

about:blank[[.underline]#2.3Engines & Middleware5#]

about:blank[[.underline]#2.4File Format5#]

about:blank[[.underline]#2.5Technical Code5#]
____

about:blank[[.underline]#3Technical Feature5#]

____
about:blank[[.underline]#3.1Feature A5#]

about:blank[[.underline]#3.2Feature B6#]
____

about:blank[[.underline]#4Technical Design6#]

____
about:blank[[.underline]#4.1System Architecture6#]

about:blank[[.underline]#4.2Class Diagram7#]

about:blank[[.underline]#4.3Database Diagram8#]
____

about:blank[[.underline]#5Administrative Data8#]

____
about:blank[[.underline]#5.1Server8#]

about:blank[[.underline]#5.2Database8#]

about:blank[[.underline]#5.3Other8#]
____

about:blank[[.underline]#6Reusable Codes8#]

____
about:blank[[.underline]#6.1FB Module8#]

about:blank[[.underline]#6.2Blablabla Module9#]
____

about:blank[[.underline]#7Other Notes9#]

￼

[arabic]
. *Introduction*

Incremental game merupakan game di mana player diharuskan mengumpulkan
koin untuk meningkatkan level resource dan membuka resource berikutnya.
Koin dapat dihasilkan secara otomatis setiap detiknya. Untuk mempercepat
menghasilkan poin, user dapat melakukan tap pada objek koin tersebut.
Jumlah koin yang bertambah tergantung dari resource apa saja yang sudah
terbuka dan level dari masing-masing resource tersebut. Semakin tinggi
level resource, dan semakin banyak resource yang terbuka, maka akan
semakin banyak pula koin yang dihasilkan.

[arabic]
. {blank}
+
____
*_Purpose & Objective_*
____

Incremental game ini ditujukan untuk pemain casual yang dapat dimainkan
di sela-sela kesibukannya. Tujuan utama dari game ini adalah mendapatkan
koin sebanyak-banyaknya dari resource yang tersedia.

[arabic, start=2]
. {blank}
+
____
*_Project Scope_*
____

Pada game ini akan diimplementasikan fitur-fitur sebagai berikut:

* Auto Collect Coin
* Tap to increment coin
* Upgrade Resource Level
* Unlock Achievement
* Save and Load Data to Cloud and Local Storage

[arabic, start=2]
. *Technical Overview*
[arabic]
.. {blank}
+
____
*_Target System Requirements_*
____

*Platform/OS*: Android 4.1 API level 16

*RAM*: 512MB

[arabic, start=2]
. {blank}
+
____
*_Tools Used_*
____

[cols=",,",]
|===
|*Users* |*Tool* |*Use*
|*Prog* |Java SDK |*Jdk_v1.8.0 and jre_v1.8.0*
|*Prog* |Firebase SDK |*Ver 8.3.0*
|*Prog* |Unity |*Ver 2018.3.3f1*
|===

[arabic, start=3]
. {blank}
+
____
*_Engines & Middleware_*
____

Game ini akan dibuat dengan menggunakan Unity2D game engine.

[arabic, start=4]
. {blank}
+
____
*_File Format_*
____

[cols=",,",]
|===
|*File type* |*Extension* |*Description*
|*Image Assets* |.png |Image used in game
|*Sound Assets* |.mp3 |SFx & BGM used in game
|*Code Script* |.cs |Game Script
|===

[arabic, start=5]
. {blank}
+
____
*_Technical Code_*
____
[arabic]
.. {blank}
+
____
*Technical specification*
____

[cols=",",]
|===
|*Type* |*Description*
|*Platform* |Android Mobile
|*Programming Language* |C#
|===

[arabic, start=3]
. *Technical Feature*

3.1 Auto Collect System

Pada sesi ini membuat auto collect sytem dimana ketika player berada
pada screen gameplay, maka koin otomatis akan bertambah setiap detiknya
tergantung pada resource yang terbuka dan level dari resource tersebut.

3.1.1 Persiapan Pertama menyiapkan toggle mode lain pada resource UI,
kemudian menambahkan script untuk mengubah tampilan resource UI.

3.1.2 Menampilkan Info Gold Membuat game object baru yang nantinya akan
menampilkan gold info kemudian memodifikasi script pada game manager

3.1.3 Selected Implementation Implementasi yang digunakan adalah membuat
UI terlebih dahulu dan membuat script gamemanager.cs yang berisi tentang
modifikasi script untuk menyimpan dan menampilkan fitur auto collect
system.

3.2 Incremental Tap

Penjelasan fitur dan problem yang dihadapi, dan solusinya Pada fitur ini
memuat tentang cara agar object coin dapat di tap dan coin akan
bertambah.

3.2.1 Menambahkan fungsi tap collect Membuat game object baru yang
menampilkan tap text ketika di klik, kemudian menambahkan script bernama
TapText.cs lalu dimasukkan ke dalam game object Tap Text.

3.2.2 Selected Implementation Memasukkan script TapText.cs dalam game
object Tap Text dan memodifikasi script GameManager agar dapat
meng-generate coin ketika di tap oleh player.

3.3 Upgrade Resource

fitur ketika player dapat upgrade level ketika memperoleh coin yang
sudah ditentukan.

3.3.1 Button Resource UI Memodifikasi kode pada ResourceController untuk
menambahkan button dan listener pada UI sehingga dapat di klik.

3.3.2 Menambahkan perbedaan warna upgrade Menambahkan kode pada script
GameManager untuk menambahkan perubahan sprite pada resource. Kemudian
memasukkan seluruh script pada array ResourcesSprites.

3.3.3 Selected Implementation Pada modifikasi script ResourceController
dan GameManager kali ini akan mebambahkan button dan listener pada UI
sehingga dapat di klik dan juga menambahkan perubahan sprite pada
resource.

3.4 Unlock Resources

Fitur ketika player dapat meng-unlock resources yang tersedia
menggunakan coin yang diperoleh.

3.4.1 Menambahkan Resource baru Memodifikasi kode pada
ResourceController untuk menambahkan system unlock ketika resource UI di
klik pada waktu resource belum di unlock.

3.4.2 Memodifikasi Script GameManager.cs Menambahkan kode pada script
GameManager untuk memunculkan hanya satu buah resource yang dapat di
unlock selanjutnya saja, bukan menampilkan semuanya.

3.4.3 Selected Implementation Pada modifikasi script ResourceController
dan GameManager kali ini akan mebambahkan system unlock ketika resource
UI di klik pada waktu resource belum di unlock dan meunculkan haya satu
buah resource yang dapat di unlock.

3.5 Achievement

Fitur ketika player dapat melihat pop up achievement ketika meng-unlock
achievement

3.5.1 Mempersiapkan UI Achievement Membuat game object baru dengan
mengatur Rect-Transform agar peletakan pop up sesuai dengan yang
diinginkan.

3.5.2 Membuat Script AchievementController.cs Membuat script ini dibuat
sebagai singleton, agar memudahkan pemanggilan event achievement yang
terlalu beragam. Script ini juga sekaligus memunculkan pop up
achievement ketika achievement berhasil dicapai. Kemudian memasukkan
script ini pada game object Achievement Controller.

3.5.3 Selected Implementation Solusi yang digunakan adalah membuat UI
Achievement dengan menggunakan Rect-Transform bottom-center dengan POS Y
= 25 dan paragraph middle. Kemudian memasukkan script
AchievementController.cs ke game object Achievement Controller.

3.6 Save and Load Data to Cloud and Local

Save data seperti data banyak koin dan level resource di Cloud Storage
dan Local Storage. Data ini juga nanti akan digunakan untuk meload data
ke local device. Ketika data yang ada di local storage dihapus, maka
data bisa dipulihkan dengan mengambil data dari cloud.

3.6.1 Setup storage dashboard pada firebase yang nantinya dapat
digunakan untuk menyimpan progress user dan mengubah rulesnya menjadi
allow read, write: agar semua user dapat mengakses secara public.

3.6.2 Upload progress to cloud dengan cara menambahkan upload ke cloud
pada fungsi save dan menambahkan parameter true pada pemanggilan save
yang berada di script UserDataManager.cs dan ResourceController.cs

3.6.3 Setup storage dashboard yang dapat digunakan untuk menyimpan data
progress user di firebase dan menambahkan upload ke cloud fungsi save
dan menambahkan parameter true pada pemanggilan save yang berada di
script UserDataManager.cs dan ResourceController.cs.

[arabic, start=4]
. *Technical Design*
[arabic]
.. {blank}
+
____
*_Class Diagram_*
____

image:media/image2.png[image,width=623,height=422]

[arabic, start=2]
. {blank}
+
____
*_Activity Diagram_*
____

____
image:media/image3.png[image,width=623,height=270]
____

[arabic, start=5]
. {blank}
+
____
*Administrative Data*
____
[arabic]
.. {blank}
+
____
*_Server_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP | |
|Domain name | |
|Username | |
|Password | |
|===

[arabic, start=2]
. {blank}
+
____
*_Database_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP | |
|Domain name | |
|Server username | |
|Sserver password | |
|DB username | |
|DB password | |
|===

[arabic, start=3]
. {blank}
+
____
*_Other_*
____

[cols=",,",]
|===
|Item |Value |Note
|Google store account | |
|Google Firebase Account |m.fahminuraziz93@gmail.com |
|Apple developer id | |
|Username | |
|Password | |
|===

[arabic, start=6]
. *Reusable Codes*

* GameManager.cs

Digunakan untuk mengatur core gameplay secara keseluruhan, mulai dari
UI, auto collect system, generate incremental tap, generate upgrade
level, dan unlock resources

* ResourceController.cs

Digunakan untuk generate resource button, incremental tap, upgrade
level, unlock resources dan menampilkan achievement pop up.

* TapText.cs

Digunakan untuk menampilkan text berupa jumlah koin yang bertambah
ketika sprite coin di tap

* AchievementController.cs

Digunakan untuk menampilkan pop up achievement ketika unlock resource
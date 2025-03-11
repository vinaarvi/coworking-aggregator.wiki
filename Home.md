Welcome to the coworking-aggregator wiki! MeetHub adalah sebuah platform aggregator yang memudahkan pengguna untuk mencari dan menemukan ruang meeting dari berbagai coworking space dengan konsep mirip Airbnb, tetapi tanpa transaksi langsung di platform.

# Mockup Tampilan Utama
Berikut adalah desain tampilan utama untuk platform Coworking Aggregator:

[Mockup Tampilan](https://www.figma.com/design/aXliwAL0v0qKQxx71ZBO23/MeetHub?node-id=0-1&t=xLrOaElrwJ1sFF2k-1)

## **Navigation Bar (Taskbar)**
- **Popular Spaces**: Menampilkan daftar coworking space popular dengan rating tertinggi.
- **About Us**: Informasi mengenai MeetHub.
- **Open Map**: Membuka peta yang menampilkan coworking space.

## **Search Bar**
- **What are you planning**: Pengguna dapat memilih jenis aktivitas (seperti Meeting, Workshop)
- **Where**: Input lokasi.
- **When**: Memilih waktu.
- **Search Button**: Mencari coworking space sesuai filter yang telah dimasukkan.

# ERD Database
Berikut adalah diagram Entity-Relationship (ERD) untuk sistem Coworking Aggregator:

[ERD Database](https://drive.google.com/file/d/1A9ddbfCDAQVffWftYEYWy8qcTztSHdLx/view)

## **Tabel Places**
Tabel ini berisi informasi detail mengenai berbagai tempat coworking space, seperti:
- **Name**: Menyimpan informasi tentang nama dari coworking space.
- **Address**: Lokasi lengkap coworking space.
- **City**: Kota tempat coworking space berada.
- **Latitude & Longitude**: Koordinat geografis coworking space.
- **Desctiption**: Informasi singkat mengenai coworking space.
- **Rating**: Skor yang telah diberikan pengguna.
- **Rating_source**: Sumber dari rating tersebut (misalnya, Google Maps).
- **Price_range**: Kisaran harga yang ditawarkan oleh coworking space tersebut.
- **Capacity**:  Jumlah Maksimal orang yang dapat ditampung dalam tempat tersebut.

## **Tabel Facilities**
Tabel ini berisi daftar fasilitas yang tersedia dalam coworking space tersebut.

## **Tabel Activities**
Tabel ini menyimpan daftar aktivitas yang dapat dilakukan di coworking space, seperti:
- **Meeting**
- **Workshop**
- **Class**
- **Co-working Space**

## **Tabel Cached_Reviews**
Tabel ini menyimpan ulasan pengguna mengenai coworking space. Informasi yang disimpan meliputi:
- **Review ID** : Identitas unik dari setiap ulasan.
- **Place ID**: Coworking space yang diberikan ulasan. 
- **Username**: Nama pengguna yang memberikan review. 
- **Rating**: Skor yang diberikan oleh pengguna. 
- **Comment**: Komentar atau pendapat pengguna mengenai coworking space tersebut. 
- **Timestamp**: Waktu ketika review diberikan. 
- **Updated_at**: Waktu terakhir kali review diberikan.

## **Tabel Place_Facilities**
Tabel ini merupakan tabel relasi antara Tabel Places (coworking space) dan Tabel Facilities (fasilitas yang tersedia).

## **Tabel Place_Activities**
Tabel ini merupakan tabel relasi antara Tabel Places (coworking space) dan Tabel Acitivities (aktivitas yang dapat dilakukan).

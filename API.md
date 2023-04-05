# CoolMovie API Docs (V2)

**Base Endpoint : http://localhost:500/api/v2/**  
**Authentication : Bearer {token}**  

&ensp;&ensp;&ensp;&ensp; Dokumentasi ini digunakan untuk para kontributor yang berkontribusi terhadap projek ini. Tidak semua API akan dijelaskan di sini, Karena sudah ada Swagger UI yang membantu para kontributor terutama Frontend. Jika memang masih kurang jelas dan butuh bantuan silahkan hubungi owner.

## 1. Photo

### [POST] photos/profile-upload 
Request : 
```
Content-Type : multipart/form-data  
```
&ensp;&ensp;&ensp;&ensp; Endpoint ini menerima **BLob** dan resolusi maksimal adalah 500x500, jika lebih makan akan di potong secara otomatis di bagian wajah. data akan dilakukan stream reader di bagian backend. Dengan melakukan **append** saat melakukan request dengan nama data **"File"**. Perhatikan nama Blob yang akan di append saat melakukan request. **JIKA NAMA FILE TIDAK SAMA MAKA STREAM TIDAK AKAN BISA MEMBACA**. Kurang lebih penulisan akan menjadi seperti ini.  
```JavaScript
let formData = new FormData();
        formData.append('File', Blob);
        return axios.post<Photo>('/photos/profile-upload', formData, {
            headers: { 'Content-Type': 'multipart/form-data' }
        })
```

### [DELETE] photos/{publicId}/profile-delete
&ensp;&ensp;&ensp;&ensp; Endpoint digunakan untuk menghapus foto yang dimiliki user. Jika bukan user yang mimiliki foto tersebut, maka user tidak bisa menghapus foto. **FOTO TIDAK AKAN BISA DIHAPUS JIKA DIA MAIN FOTO**. Request akan disupply melalui route {publicId} yang akan digunakan backend untuk berkomunikasi dengan Cloudinary.

### photos/{publicId}/profile-manage-main
&ensp;&ensp;&ensp;&ensp; Satu endPoint ini akan digunakan untuk mengganti main photo yang sudah ada ke foto yang baru. **USER TIDAK AKAN BISA SET MAIN FOTO JIKA FOTO SUDAH DALAM STATUS MAIN**, Request akan disupply melalui route {publicId} yang akan digunakan backend untuk berkomunikasi dengan database.

## 2. Profile
### [PUT] profile/
&ensp;&ensp;&ensp;&ensp; Endpoint ini hanya perlu supply body request yang akan digunakan untuk mengupdate entity yang ada di database. Backend hanya perlu token dari setiap user untuk tahu mana entity yang tepat di database untuk di update.
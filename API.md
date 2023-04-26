# Photo Endpoints

## Upload To Cloudinary

Endpoint ini digunakan untuk mengunggah foto ke server. Terdapat tiga jenis mode yang dapat dipilih yaitu square, landscape, atau portrait.

### Request

- Method: POST
- URL: http://localhost:5000/api/v2/upload
- Header: -
- Body: 
    - file: file foto yang akan diunggah dalam bentuk form-data
    - mode: mode foto yang diinginkan (square, landscape, atau portrait) dalam bentuk query parameter

### Response

Jika request berhasil, maka response yang dihasilkan akan berupa JSON yang memiliki dua property yaitu PublicId dan Url. PublicId adalah id publik dari foto yang diunggah, sedangkan Url adalah URL foto yang dapat diakses. Jika terdapat kesalahan pada request, maka response akan berisi pesan error.

Contoh response sukses:
```
{
    "PublicId": "abc123",
    "Url": "https://example.com/photos/abc123"
}
```
Contoh response error:
```
{
    "error": "Please provide the correct parameters."
}
```

## Save Photo TO Database

Endpoint Save Photo digunakan untuk menyimpan foto baru ke dalam database. Endpoint ini hanya dapat diakses oleh pengguna dengan peran 'admin'. Parameter yang diizinkan adalah 'movie', 'actor', atau 'director'.

### Request:
- Method: PUT
- Endpoint: http://localhost:5000/api/v2/save
- Header: Authorization dengan token JWT
- Body: PhotoResponder (berisi PublicId dan Url foto)
- Query: PhotoQuery (berisi 'to' dan 'id' jika parameter adalah 'actor', 'director', atau 'movie')

### Response:
- Jika berhasil, status code 200 dan ResultValidator<Unit> dengan Value Unit
- Jika gagal, status code 400 dan ResultValidator<Unit> dengan pesan error

### Penggunaan:
- Pastikan sudah memiliki token JWT dengan peran 'admin'
- Kirimkan request dengan method PUT ke /save dengan menyertakan header Authorization dan body PhotoResponder
- Jika ingin menyimpan foto ke 'movie', 'actor', atau 'director', sertakan parameter 'to' dan 'id' pada query
- Jika parameter tidak sesuai, akan mengembalikan pesan error
- Jika berhasil, akan mengembalikan status code 200 dan Value Unit
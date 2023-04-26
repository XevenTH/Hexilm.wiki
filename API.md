# Photo Endpoints

## Upload To Cloudinary

Endpoint ini digunakan untuk mengunggah foto ke server. Terdapat tiga mode foto yang dapat dipilih yaitu square, landscape, atau portrait.

### Request

- Method: POST
- URL: http://localhost:5000/api/v2/upload
- Body: 
    - file: file foto yang akan diunggah dalam bentuk form-data
    - mode: mode foto yang diinginkan (square, landscape, atau portrait) dalam bentuk query parameter

### Response

Jika request berhasil, maka response yang dihasilkan berupa JSON dengan property PublicId dan Url. PublicId adalah id publik dari foto yang diunggah, sedangkan Url adalah URL foto yang dapat diakses. Jika terdapat kesalahan pada request, maka response akan berisi pesan error.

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

**Endpoint:** `PUT /save`

**Deskripsi:** Endpoint untuk menyimpan foto baru ke database

**Authorization:**
- Role: `admin`

**Query Parameters:**
- `id` (required) - ID untuk objek yang ingin disimpan foto-nya (ID User, Actor, Director, atau Movie)
- `to` (required) - Jenis objek yang ingin disimpan foto-nya (user, actor, director, atau movie)

**Request Body:**
- `photoResponder` (required) - Data foto yang ingin disimpan ke database

**Response:**
- Status Code 200 OK jika berhasil disimpan, atau 400 Bad Request jika terjadi kesalahan.

**Contoh Penggunaan:**

```javascript
fetch('https://example.com/save?id=1&to=user', {
  method: 'PUT',
  headers: {
    'Authorization': 'Bearer <access_token>',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    photoResponder: {
      publicId: 'abc123',
      url: 'https://example.com/images/abc123.jpg'
    }
  })
})
  .then(response => {
    if (!response.ok) {
      throw new Error('Error saving photo to database');
    }
    return response.json();
  })
  .then(data => {
    console.log('Photo saved successfully!');
  })
  .catch(error => {
    console.error(error);
  });
```
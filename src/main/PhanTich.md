# Phan tich va de xuat huong xu ly

## 1. Hai cach co the ap dung

### Cach 1: Truyen du lieu bang input hidden o phia client
Thong tin nhap o buoc truoc duoc gui sang buoc sau thong qua cac truong `input type="hidden"`.
Sau moi lan submit, toan bo du lieu hien co se di kem request de tiep tuc qua buoc tiep theo.

### Cach 2: Dung `@SessionAttributes` o phia server
Du lieu duoc tam giu trong session tren server.
O buoc 1, nguoi dung nhap thong tin ban dau; sang buoc 2 thi du lieu cu van duoc giu lai va bo sung them; den buoc 3 co the lay toan bo thong tin de luu vao database.

## 2. So sanh nhanh giua hai giai phap

| Tieu chi | input hidden | @SessionAttributes |
| --- | --- | --- |
| Bao mat | Thap, co the bi sua bang F12 | Cao hon vi du lieu nam tren server |
| Do phuc tap | Don gian | Trung binh |
| Tai nguyen server | Gan nhu khong anh huong | Co the tang neu so luong session lon |

## 3. Lua chon de xuat

Nen uu tien `@SessionAttributes` vi cach nay an toan hon va de quan ly khi form co nhieu buoc, nhieu truong du lieu.
Tuy vay, can xoa session sau khi hoan tat de tranh chiem bo nho khong can thiet.
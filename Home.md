### 1412420
#### Yêu cầu 1
###### Tạo tài khoản cho các nhân viên trong bảng Nhân Viên. Tên tài khoản trùng với mã nhân viên. Tạo ít nhất 5 tài khoản cho mỗi vị trí: trưởng dự án, trưởng phòng, trưởng chi nhánh, nhân viên, giám đốc và ít nhất 5 dòng cho các bảng dữ liệu còn lại
###### Giải thích
- Tạo schema theo yêu cầu
- Generate mỗi bả 5 - 10 dòng dữ liệu 
#### Yêu cầu 3 
###### Chỉ trưởng phòng được phép cập nhật và thêm thông tin vào dự án (DAC)
###### Giải thích
- Ý tưởng: do yêu cầu là DAO, nên đơn giản ta chỉ cần tạo role, cấp quyền insert, update trên bảng `Dự án` cho role đó. Sau đó grant role cho các nhân viên là trưởng phòng
- Cách làm chi tiết
  + Tạo role `Truong_Phong_r`</br>
`create role Truong_Phong_r;`
  + Grant insert, update trên bảng `Du An` cho role.</br>
`grant insert, update on DuAn to Truong_Phong_r;`
  + Cấp role ``Truong_Phong_r`` co các trưởng phòng bằng hàm ``GrantRoleToTruongPhong`` (file script)
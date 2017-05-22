### 1412420
#### Yêu cầu 1
###### Tạo tài khoản cho các nhân viên trong bảng Nhân Viên. Tên tài khoản trùng với mã nhân viên. Tạo ít nhất 5 tài khoản cho mỗi vị trí: trưởng dự án, trưởng phòng, trưởng chi nhánh, nhân viên, giám đốc và ít nhất 5 dòng cho các bảng dữ liệu còn lại
###### Giải thích
- Tạo schema theo yêu cầu
- Generate mỗi bả 5 - 10 dòng dữ liệu 
#### Yêu cầu 3 
###### Chỉ trưởng phòng được phép cập nhật và thêm thông tin vào dự án (DAC)
###### Giải thích
- Ý tưởng: do yêu cầu là DAC, nên đơn giản ta chỉ cần tạo role, cấp quyền insert, update trên bảng `Dự án` cho role đó. Sau đó grant role cho các nhân viên là trưởng phòng
- Cách làm chi tiết
  + Tạo role `Truong_Phong_r`</br>

> `create role Truong_Phong_r`
  + Grant insert, update trên bảng `Du An` cho role.

> `grant insert, update on DuAn to Truong_Phong_r;`
 + Cấp role `Truong_Phong_r` co các trưởng phòng bằng hàm `GrantRoleToTruongPhong` (file script)

#### Yêu cầu 4
###### Giám đốc được phép xem thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi) (DAC).
- Ý tưởng: yêu cầu là DAC, với các thuộc tính cross table, nên ta sẽ tạo view đúng với các yêu cầu select, sau đó tạo role và cấp cho role đó quyền select trên view vừa tạo. Sau cùng chỉ cần grant role đó cho user giám đốc
- Cách làm chi tiết:
  + Tạo view `DuAn_View_1a`
  > `create or replace view DuAn_View_1a`
`as`
  `select d.MaDA, d.TenDA, d.KinhPhi, p.TenPhong PHONGCHUTRI, cn.TenCN CHINHANHCHUTRI, nv.HoTen TRUONGDUAN, ct.SoTien TONGCHI
    from DuAn d
      join PhongBan p on p.MaPhong = d.PhongChuTri
        join ChiNhanh cn on cn.MaCN = p.ChiNhanh
          join NhanVien nv on nv.MaNv = d.TruongDA
            join ChiTieu ct on ct.DuAn = d.MaDA;`
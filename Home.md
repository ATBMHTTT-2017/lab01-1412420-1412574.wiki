### 1412420
#### #Yêu cầu 1
###### Tạo tài khoản cho các nhân viên trong bảng Nhân Viên. Tên tài khoản trùng với mã nhân viên. Tạo ít nhất 5 tài khoản cho mỗi vị trí: trưởng dự án, trưởng phòng, trưởng chi nhánh, nhân viên, giám đốc và ít nhất 5 dòng cho các bảng dữ liệu còn lại
###### Giải thích
- Tạo schema theo yêu cầu
- Generate mỗi bả 5 - 10 dòng dữ liệu 
#### #Yêu cầu 3 
###### Chỉ trưởng phòng được phép cập nhật và thêm thông tin vào dự án (DAC)
###### Giải thích
- Ý tưởng: do yêu cầu là DAC, nên đơn giản ta chỉ cần tạo role, cấp quyền insert, update trên bảng `Dự án` cho role đó. Sau đó grant role cho các nhân viên là trưởng phòng
- Cách làm chi tiết
  + Tạo role `Truong_Phong_r`</br>

    > `create role Truong_Phong_r`
  + Grant insert, update trên bảng `Du An` cho role.

    > `grant insert, update on DuAn to Truong_Phong_r;`
 + Cấp role `Truong_Phong_r` co các trưởng phòng bằng hàm `GrantRoleToTruongPhong` (file script)

#### #Yêu cầu 4
###### Giám đốc được phép xem thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi) (DAC).
- Ý tưởng: yêu cầu là DAC, với các thuộc tính cross table, nên ta sẽ tạo view đúng với các yêu cầu select, sau đó tạo role và cấp cho role đó quyền select trên view vừa tạo. Sau cùng chỉ cần grant role đó cho user giám đốc
- Cách làm chi tiết:
  + Tạo view `DuAn_View_1a`
    > `create or replace view DuAn_View_1a`<br/>
`as`<br/>
  `select d.MaDA, d.TenDA, d.KinhPhi, p.TenPhong PHONGCHUTRI, cn.TenCN CHINHANHCHUTRI, nv.HoTen TRUONGDUAN, ct.SoTien TONGCHI`<br/>
    `from DuAn d`<br/>
      `join PhongBan p on p.MaPhong = d.PhongChuTri`<br/>
        `join ChiNhanh cn on cn.MaCN = p.ChiNhanh`<br/>
          `join NhanVien nv on nv.MaNv = d.TruongDA`<br/>
            `join ChiTieu ct on ct.DuAn = d.MaDA;<br/>`
  + Tạo role `Giam_Doc`
    > `create role Giam_Doc` 
  + Grant select trên view `DuAn_View_1a` cho role `Giam_Doc`
    > `grant select on DuAn_View_1a to Giam_Doc;`
#### #Yêu cầu 6
###### Tất cả nhân viên bình thường (trừ trưởng phòng, trưởng chi nhánh và các trưởng dự án) chỉ được phép xem thông tin nhân viên trong phòng của mình, chỉ được xem lương của bản thân (VPD)
- Ý tưởng: để lấy được phòng của nhân viên trong function tạo VPD, bắt buộc ta phải select trên bảng nhân viên, nhưng nếu là thế sẽ gặp vấn đề self-references khi áp dụng policy này trên bảng nhân viên, dẫn tới bị lỗi. Giải phảp là ta sẽ tạo một view, trong function thì ta select trên bảng, và áp dụng policy này cho view, như vậy sẽ giải quyết được vấn đề self-references
- Cách thực hiện chi tiết
   + Tạo function `xem_thong_tin_nhan_vien`
     + Tham số schema và object như VPD qui định
     + Nếu là trưởng phòng hoặc trưởng chi nhánh hoặc trưởng dự án thì ta sẽ return điều kiện rỗng
       > `select case`<br/>
          `when exists(select * from PhongBan where TruongPhong = user)`<br/>
           `then 1`<br/>
           `else 0`<br/>
          `end into truong_phong`<br/>
          `from dual;`<br/>
     với câu lệnh này ta sẽ nhận được biến `trong_phong` = 1 nếu là trưởng phòng, tương tự cho trưởng chi nhánh và trưởng dự án
      + Tiếp theo sẽ xét xem user có phải là một trong ba vị trí này không
         > `if (truong_phong = 1 or truong_chi_nhanh = 1 or truong_du_an = 1)`
      nếu không thì ta sẽ return `'MaPhong = '||phong;`
      + Lưu ý trước khi return ta kiểm tra 
         > `select (`<br/>
         `select MaPhong from  NhanVien where MaNV = user`<br/>
         `) into phong from dual;`<br/>
        để kiểm tra xem user có thuộc về phòng nào không, nếu có ta return về bình thường `'MaPhong = '||phong;` ngược lại return về một điệu kiện luôn sai `1 = 0`
    + Tạo view `nhan_vien_1a_v`
      > `create view nhan_vien_1a_v`<br/>
      `as`<br/>
      `select * from NhanVien;`<br/>
    + Áp dụng policy cho view này theo syntax
      > `begin` <br/>
       `DBMS_RLS.add_policy (`<br/>
       `object_schema => 'admin_bt1',`<br/>
       `object_name => 'nhan_vien_1a_v',`<br/>
       `policy_name => 'nhan_vien_p1a',`<br/>
       `function_schema => 'admin_bt1',`<br/>
       `policy_function => 'xem_thong_tin_nhan_vien',`<br/>
       `statement_types => 'select'`<br/>
       `);`<br/>
       `end;`<br/>
    + Tạo role `Nhan_Vien_1a_r`
      > `grant create session to Nhan_Vien_1a_r;`
    + Grant select trên view `nhan_vien_1a_v` cho role này
      > `grant select on nhan_vien_1a_v to Nhan_Vien_1a_r;`
    + Grant role vừa tạo cho các nhân viên
#### #Yêu cầu 8
##### Trưởng phòng chỉ được phép đọc thông tin chi tiêu của dự án trong phòng ban mìnhquản lý. Với những dự án không thuộc phòng ban của mình, các trưởng phòng được phép xem thông tin chi tiêu nhưng không được phép xem số tiền cụ thể (VPD)

Phân tích lỗi gộp danh sách phát được chia sẻ trên Zing MP3

Mục 1 – Hai danh sách ngay sau lệnh nối cũ

Ký hiệu M là node của mine trước khi nối, S là node của shared. Cùng ký hiệu nghĩa là cùng một đối tượng node.

mine.head → M1(ZM001) → M2(ZM002) → M3(ZM003) → S1(ZM003) → S2(ZM004) → S3(ZM005) → None

shared.head → S1(ZM003) → S2(ZM004) → S3(ZM005) → None

mine.tail → M3(ZM003)

shared.tail → S3(ZM005)

Node ZM003 thứ hai, ZM004 và ZM005 đều là node gốc của shared. Sau khi nối, có thể đi đến ba node đó từ head của cả hai danh sách. mine chỉ được nối vào chuỗi node của shared nên cả hai dùng chung phần đuôi.

Mục 2 – Vì sao ZM006 xuất hiện trong mine

shared.add_last("ZM006") gắn node ZM006 vào next của S3 rồi dời shared.tail đến node mới. Khi duyệt mine từ head, chương trình cũng đi qua S3. Vì next của S3 vừa thay đổi, mine.to_text() đi tiếp đến ZM006. Trong khi đó, mine.size vẫn là 6 vì thao tác thêm chỉ tăng size của shared.

Mục 3 – Thêm ZM007 khi mine.tail còn trỏ sai

Sau lệnh nối, mine.tail vẫn là M3, node ZM003 ban đầu của mine. Nếu gọi mine.add_last("ZM007") lúc này, phương thức gán M3.next thành node ZM007. Liên kết từ M3 sang S1 bị ghi đè, nên ZM003 thứ hai, ZM004 và ZM005 biến mất khỏi đường đi từ mine.head. mine hiện duyệt ra ZM001 → ZM002 → ZM003 → ZM007 → None, trong khi size tăng từ 6 lên 7.

shared vẫn duyệt từ S1 qua ZM003, ZM004 và ZM005. Nếu shared đã thêm ZM006 trước đó thì shared vẫn giữ ZM006, còn mine cũng mất đường đi tới bài này sau khi M3.next bị ghi đè.

Mục 4 – Chép bài sang một node mới

Hàm đi từ source.head, đọc từng mã bài và gọi target.add_last(mã) cho bài đủ điều kiện. add_last tạo node mới và cập nhật head, tail, size của target. Đường liên kết của source giữ nguyên. Sau khi gộp ví dụ mẫu, node ZM004 và ZM005 trong mine là hai node khác với hai node cùng mã trong shared.

Mục 5 – Bỏ qua bài đã có và đếm số bài thêm

Gọi target.find(mã) để tìm bài. Kết quả là None nếu chưa có, hoặc chỉ số tính từ 0 nếu đã có. So sánh bằng is None để vị trí 0 cũng được nhận diện là đã tồn tại. Chỉ tăng biến đếm sau mỗi lần target.add_last. Nếu source chứa cùng một mã nhiều lần, lần thứ hai tìm thấy bản vừa được thêm nên bị bỏ qua. Hàm trả đúng số node mới được tạo.

Mục 6 – Danh sách đích rỗng

Trong mã cũ, target.tail là None khi danh sách đích rỗng. Lệnh gán target.tail.next vì vậy gây AttributeError. Cách mới dùng add_last, vốn đã gán cả head lẫn tail khi thêm bài đầu tiên. append_all không cần nhánh riêng cho đích rỗng. Nếu nguồn rỗng, vòng duyệt chạy 0 lượt và hàm trả 0.

Mục 7 – Độ phức tạp

Gọi n là số bài ban đầu của đích và m là số bài của nguồn. Cách cũ chỉ gán liên kết và cập nhật số đếm nên tốn O(1), nhưng bỏ qua việc kiểm tra trùng và tạo node mới.

Cách mới duyệt m node nguồn. Khi xét bài thứ i tính từ 0, đích có tối đa n + i node. Tìm tuyến tính có thể phải xét tất cả các node đó. Trường hợp xấu nhất, tổng số so sánh là mn + m(m − 1)/2. Cộng thêm O(m) để duyệt nguồn, thời gian xấu nhất là O(m(n + m)) với m ≥ 1. find là phần tốn thời gian nhất vì add_last chỉ mất O(1) cho mỗi bài được thêm.

Biến con trỏ và biến đếm chiếm O(1) bộ nhớ phụ. Có tối đa m node mới thuộc kết quả trong danh sách đích.

Mục 8 – Khi có thể nối thẳng

Có thể nối thẳng khi chuyển quyền sở hữu toàn bộ node từ một danh sách tạm sang danh sách đích. Nguồn phải được đặt lại head, tail và size về trạng thái rỗng sau khi chuyển. Hai danh sách ban đầu cần có các chuỗi node tách biệt. Nếu nghiệp vụ yêu cầu mã duy nhất thì phải biết trước hai danh sách không chứa mã trùng trong phần sẽ nối. Khi đích rỗng, nhận trực tiếp head và tail của nguồn. Khi đích có bài, nối tail cũ với head nguồn rồi cập nhật tail và size.

Kết quả kiểm tra

Kịch bản chạy thử in đúng bảy dòng. Bộ pytest gốc đạt 5/5. Kiểm tra bổ sung xác nhận node được thêm có danh tính khác node nguồn và một mã trùng ngay trong nguồn chỉ được thêm một lần.

## Hướng dẫn sử dụng CTU Extension

CTU Extension là một công cụ hữu ích dành cho sinh viên CTU với một số tính năng như gợi ý thời khóa biểu dựa trên kế hoạch học tập và bỏ qua captcha khi đăng nhập vào hệ thống quản lý

![image](https://github.com/thangved/ctu-extension/assets/71591953/a0deba5e-99bf-4b83-8525-9057d476f74c)

### Cài đặt

Để bắt đầu sử dụng bạn cần cài đặt tiện ích này từ một trong số phương thức dưới đây

1. Cài đặt tự động từ [Google Chrome Store](https://chrome.google.com/webstore/detail/ctu-extension/lggkifjaacghbpebpcbaneimpogjbnmf)
1. Cài đặt thủ công từ mã nguồn trên [Github](https://github.com/thangved/ctu-extension)

Sau khi cài đặt thành công, bạn sẽ thấy biểu tượng của CTU Extension xuất hiện trong danh sách tiện ích của trình duyệt

![image](https://github.com/thangved/ctu-extension/assets/71591953/3b7f36fd-aa48-4783-a4b3-9219b72e074c)

### Giới thiệu giao diện

Sau khi bạn đăng nhập vào hệ thống quản lý, bạn sẽ thấy giao diện của tiện ích xuất hiện như trong hình

*Giao diện của tiện ích được xây dựng trên nền thư viện [React](https://react.dev/) và [Ant Design](https://ant.design/)*

![image](https://github.com/thangved/ctu-extension/assets/71591953/7d8cd7ab-9e5e-40a5-b5a2-ad81c410c157)

#### Thanh điều hướng

Đây là nơi để các bạn có thể di chuyển qua lại giữa các tính năng của tiện ích (Bao gồm: Xem kế hoạch học tập, xếp thời khóa biểu và có thể sẽ có thêm tính năng khác trong tương lai)

#### Khu vực làm việc chính

Đây là nơi hiển thị các thông tin về kế hoạch học tập và thời khóa biểu của bạn phần lớn thời gian sử dụng các bạn sẽ tương tác với tiện ích trong khu vực này.

### Chức năng

Các tính năng của tiện ích này bao gồm

1. Bỏ qua captcha khi đăng nhập
1. Xem kế hoạch học tập
1. Gợi ý xếp thời khóa biểu

#### Bỏ qua captcha khi đăng nhập

Đây là tính năng đầu tiên được phát triển cho tiện ích này, nó sẽ giúp bạn bỏ qua bước xác thực captcha khi đăng nhập vào hệ thống quản lý

![image](https://github.com/thangved/ctu-extension/assets/71591953/7c3635a9-0ac7-48a5-9b87-044691a1eaee)

#### Xem kế hoạch học tập

Tính năng này sẽ giúp bạn xem kế hoạch học tập của mình, bạn có thể xem kế hoạch học tập theo các học kỳ hoặc xem toàn bộ kế hoạch học tập của mình

![image](https://github.com/thangved/ctu-extension/assets/71591953/263d5978-7d6f-4221-ad9b-c31c54b8c402)

#### Gợi ý xếp thời khóa biểu

Tính năng này sẽ giúp bạn xếp thời khóa biểu dựa trên kế hoạch học tập của mình

![image](https://github.com/thangved/ctu-extension/assets/71591953/31d43ebb-13c3-414c-8c6e-3dfa641c961e)

![image](https://github.com/thangved/ctu-extension/assets/71591953/29f04c39-1412-4730-8e7b-12a20d56813c)

Với chức năng này chúng ta có rất nhiều tùy chọn như trong hình

1. **Chọn năm học - học kỳ**: Chọn học kỳ bạn muốn xếp thời khóa biểu
1. **Xóa ngày**: Với mỗi học phần, bạn có thể xóa những ngày trong tuần mà bạn không muốn học học phần đó. Ví dụ: Ai mà lại muốn học Vi tích phân vào thứ 7 chứ!
1. **Chọn nhóm học phần**: Với mỗi học phần, bạn có thể chọn nhóm học phần mà bạn muốn học. Ví dụ: Bạn có hẹn với đứa bạn sẽ học chung môn Cơ sở dữ liệu nhóm 2 thì bạn có thể chọn nhóm 3 để khỏi học chung nó nhé :))
1. **Xóa học phần**: Bạn có thể xóa những học phần mà bạn không muốn học trong kế hoạch học tập của mình. Ví dụ: Bạn chưa muốn học Cơ sở dữ liệu nhưng nó có trong kế hoạch học tập thì bạn có thể xóa nó đi để không bị gợi ý xếp thời khóa biểu cho bạn.
1. **Giới hạn tính**: Tính năng giới hạn giúp bạn kiểm soát được số lượng thời khóa biểu được gợi ý cho bạn do việc tính toán nhiều với số lượng tổ hợp rất lớn có thể dẫn đến ứng dụng bị crash. Mặc định, giá trị này là 1000 và bạn có thể thay đổi nó theo ý muốn của mình. Lưu ý là bạn không nên để chỉ số này quá cao vì có thể gây treo máy!
1. **Duyệt lịch học**: Bạn có thể duyệt qua tất cả lịch học mà tiện ích gợi ý cho bạn và chọn một thời khóa biểu để lưu lại.
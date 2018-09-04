The view layer describes the user interface. Views are defined using XML, which is used by the web client framework to generate data-aware HTML views.

Layer view mô tả giao diện người dùng. Views được định nghĩa bằng XML, các trình duyệt sẽ sinh ra HTML từ XML.

Tất cả các view được cất trong database, nằm trong ir.ui.view models. Để thêm một view vào một module, ta dùng thẻ <record> trong file XML, nó sẽ được load vào database khi modules được cài đặt.

Bản ghi của bảng ir.ui.view record có 3 trường (fields): name, model, and arch. Một thành phần khác được import là id. It defines an XML ID identifier that can be used for other records to reference it.

The most important field is **arch**, as it contains the view definition, highlighted in the XML code listed previously. The <form> tag defines the view type, and in this case contains three fields. We added the readonly attribute to the active field, to make it read-only in the user interface.

We can see that business document views usually use three main areas: the header status bar, the sheet for the main content, and a bottom communication section, also known as chatter.

Chúng ta có thể thấy rằng phần views thường có 3 phần chính: thanh trạng thái header, sheet chứa nội dung chính, và phần giao tiếp bên dưới - thường được biết tới với tên gọi là chatter. 







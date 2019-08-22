Rails 6 được phát hành vào ngày 15 tháng 8 năm 2019 với một bài đăng trên blog của DHH Vậy - có gì mới và những phiên bản Rails cũ thì sao?

## Rails 4 & 5
### Hỗ trợ cho Rails 4 đang chậm dần
Theo chính sách bảo trì Rails chính thức vẫn liệt kê Rails 4.2.Z khi nhận các bản vá Sự cố bảo mật nghiêm trọng - nhưng nó đã được gỡ bỏ danh sách các bản vá vấn đề bảo mật thông thường.

Vì vậy, nếu bạn vẫn còn trên Rails 4 - bây giờ là thời gian để bắt đầu nâng cấp.

### Rails 5 vẫn ổn

Rails 5.0.Z vẫn nằm trong danh sách các bản vá lỗi nghiêm trọng và Rails 5.2.Z vẫn nhận được các bản cập nhật bảo mật thường xuyên; vì vậy bạn vẫn ổn trên Rails 5 (đặc biệt là 5.2 trở lên)

### Theo kịp các vấn đề bảo mật
Nếu bạn lo lắng về việc cập nhật các vấn đề bảo mật mới nhất trong Rails, hãy xem [Rails Security Policy](https://rubyonrails.org/security/) hoặc đăng ký [ Rails Security Mailing List](https://groups.google.com/forum/#!forum/rubyonrails-security)

### Cách tải phiên bản mới
Thực hiện theo các bước sau để nhận Rails 6, dựa trên trạng thái hiện tại của bạn:

### Đảm bảo bạn có Ruby 2.5.0 trở lên

Kiểm tra phiên bản ruby của bạn:

```
$ ruby -v
ruby 2.5.1p57 (2018-03-29 revision 63029) [x86_64-linux]
```

Nếu nó nhỏ hơn 2.5.0, thì bạn phải nâng cấp trước. Tôi khuyên bạn nên sử dụng RVM cho điều đó và bạn có thể cài đặt RVM và Rails mới nhất, tất cả chỉ với một lệnh

```
$ \curl -sSL https://get.rvm.io | bash -s stable --rails
```

Nếu bạn đã cài đặt RVM, thì bạn có thể nâng cấp lên ruby mới nhất với:

```
$ rvm install 2.6.3 
$ rvm use 2.6.3 --default 
```

sau đó cập nhật phiên bản gem của bạn nếu cần:

```
$ gem update --system 
Latest version already installed. Done.
```

### Cài đặt phiên bản Rails mới nhất

Với Ruby> = 2.5, bạn có thể nhận được Rails mới nhất:

```
$ gem install rails -v '6.0.0'
Fetching concurrent-ruby-1.1.5.gem
# ...
Building native extensions. This could take a while...
# ...
40 gems installed
```

Bây giờ, kiểm tra phiên bản rails của bạn!

```
$ rails -v
Rails 6.0.0
```

### Nâng cấp các dự án hiện có

Nếu bạn có dự án chạy trên Rails 5.2, thì bạn có thể cập nhật với lệnh:
```
rails app:update
```

hoặc cho Rails 4.2 trở xuống:
```
rake rails:update
```

Để biết thêm chi tiết kỹ thuật về những gì mong đợi khi nâng cấp, hãy xem [official Rails upgrade docs](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html).

### Có gì mới và thú vị

### Webpacker by default

Với những người thích mixing React và Rails và webpacker thường là lựa chọn tốt nhất để thêm npm dependencies vào các dự án Rails. Bây giờ bạn không phải lo lắng về cách tốt nhất để thiết lập tất cả - vì webpacker đã được tích hợp!

### Built in rich text editor

Trix editor là một "rich text editor" được tạo bởi Basecamp. Với Rails 6, nó được tự động thêm vào dưới dạng Action Text.

Để làm cho nó hoạt động, hãy xem [Action Text Overview](https://guides.rubyonrails.org/action_text_overview.html) hoặc [video này của DHH](https://www.youtube.com/watch?v=HJZ9TnKrt7Q) hướng dẫn bạn thiết lập nó.

### Running tests in parallel

Nếu bạn đã từng làm việc với bất kỳ dự án Rails lớn nào trước đây - thì bạn sẽ biết có thể mất bao lâu để chạy một số bộ test. Bây giờ - cuối cùng cũng có một cách xây dựng để [song song hóa các bài kiểm tra của bạn](https://guides.rubyonrails.org/testing.html#parallel-testing).

### Tải các cải tiến nhỏ khác

Để có danh sách đầy đủ tất cả các thay đổi, bạn có thể xem các thay đổi của từng phần của Rails:

[Action Cable](https://github.com/rails/rails/blob/v6.0.0/actioncable/CHANGELOG.md), 
[Action Mailer](https://github.com/rails/rails/blob/v6.0.0/actionmailer/CHANGELOG.md), 
[Action Pack](https://github.com/rails/rails/blob/v6.0.0/actionpack/CHANGELOG.md), 
[Action View](https://github.com/rails/rails/blob/v6.0.0/actionview/CHANGELOG.md), 
[Active Job](https://github.com/rails/rails/blob/v6.0.0/activejob/CHANGELOG.md), 
[Active Model](https://github.com/rails/rails/blob/v6.0.0/activemodel/CHANGELOG.md), 
[Active Record](https://github.com/rails/rails/blob/v6.0.0/activerecord/CHANGELOG.md), 
[Active Storage](https://github.com/rails/rails/blob/v6.0.0/activestorage/CHANGELOG.md), 
[Active Support](https://github.com/rails/rails/blob/v6.0.0/activesupport/CHANGELOG.md), and 
[Railties](https://github.com/rails/rails/blob/v6.0.0/railties/CHANGELOG.md)

### Bạn có nên sử dụng Rails 6

Nếu bạn đang bắt đầu một dự án Rails mới ngày hôm nay - chắc chắn bạn nên bắt đầu với Rails 6. Nó chính thức được hỗ trợ ngay bây giờ - và nếu bạn nhìn vào một số CHANGELOGS ở trên, bạn sẽ thấy rằng nhiều hệ thống con đã ổn định trong nhiều tháng.

Nếu bạn có một dự án trên Rails 5.2 trở lên - thì bạn cần có một thời gian cân nhắc trước khi bạn làm bất cứ điều gì. Nếu bạn không quan tâm đến bất kỳ cập nhật chính nào được công bố thì bạn vẫn sẽ nhận được các cập nhật bảo mật trong một thời gian.

Mặc dù vậy, bạn vẫn có thể thử chạy ứng dụng rails: cập nhật, chỉ để xem mức độ thay đổi của ứng dụng cụ thể - điều này sẽ cho bạn ý tưởng về việc sẽ có bao nhiêu công việc khi bạn quyết định nâng cấp.

Nếu bạn có một dự án trên Rails 5.0 hoặc thấp hơn - thì tôi chắc chắn sẽ xem xét nâng cấp sớm. Sẽ mất nhiều công sức hơn để nâng cấp các dự án cũ này (đặc biệt là Rails 4 trở xuống) - nhưng các bản cập nhật bảo mật đã bị dừng cho Rails <4.2 - vì vậy bây giờ (ngay sau khi rails 6 phát hành chính) là thời điểm tốt để cập nhật (để bạn không  phải có thêm nhiều thay đổi).

nguồn tham khảo: https://dev.to/chrisachard/rails-6-released-what-does-that-mean-for-you-3591
https://weblog.rubyonrails.org/2019/8/15/Rails-6-0-final-release/
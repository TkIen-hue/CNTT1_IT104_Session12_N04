# Trả lời

## bề rộng thẻ
390 px: 358px
768 px: 360px
1024 px: 236px
1280 px: 300px

## đặt thử flex-basis
50% ở khối 768 px thì mỗi dòng có 1 thẻ.
Vì ở 768 px bề rộng vùng nội dung của `.tour-list` là 736 px, nên 50% tương đương 368 px mỗi thẻ; hai thẻ cộng thêm `gap: 1rem` cần 752 px > 736 px, không đủ chỗ cho 2 thẻ trên một hàng nên thẻ thứ hai bị đẩy xuống dòng mới.
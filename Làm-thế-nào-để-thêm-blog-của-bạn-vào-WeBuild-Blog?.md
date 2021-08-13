WeBuild Blog hoạt động bằng cách tổng hợp các bài viết từ RSS feed của các tác giả, danh sách RSS feed bạn có thể tham khảo tại file [`channels.json`](https://github.com/webuild-community/federated-blog/blob/main/channels.json)

Để thêm blog của bạn vào WeBuild Blog, bạn có thể tạo một PR mới để thêm một entry như sau vào file `channels.json`:

```
{
    "name": "<your name>",
    "avatar_url": "<file name>",
    "url": "<your blog RSS feed>"
}
```

Cần lưu ý, `avatar_url` là tên file nằm trong thư mục [`/public/avatars/`](https://github.com/webuild-community/federated-blog/tree/main/public/avatars) chứ không phải là URL đến file avatar của bạn trên internet. Bạn cần phải add thêm file avatar của bạn vào thư mục này.

Nếu field `avatar_url` rỗng, thì avatar mặc định sẽ được sử dụng.

Bạn có thể tham khảo PR mẫu sau đây và làm theo: https://github.com/webuild-community/federated-blog/pull/44/files

![](https://read.webuild.community/_next/image?url=%2Favatars%2Fkaonashi.jpg&w=96&q=75)

Nếu có bất kỳ câu hỏi nào, bạn có thể tạo Issue mới nhé.
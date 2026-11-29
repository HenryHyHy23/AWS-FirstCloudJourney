---
title: "Function cho SPA"
weight: 5
chapter: false
pre: " <b> 5.10.5. </b> "
---

## 1. Tạo function

1. Mở **CloudFront → Functions → Create function**. Đặt tên `btb-spa-rewrite`, runtime `cloudfront-js-2.0`.
2. Tại tab **Build**, thay code mẫu bằng:

```javascript
function handler(event) {
    var request = event.request;
    var uri = request.uri;
    var lastSegment = uri.substring(uri.lastIndexOf('/') + 1);
    if (lastSegment.indexOf('.') === -1) {
        request.uri = '/index.html';
    }
    return request;
}
```

3. Chọn **Save changes** → **Publish → Publish function**.

![Tạo và publish function](/images/5-Workshop/5.10-CloudFront-DNS/5.10.5-SPA-Rewrite-Function/5.10.5-step-1.png)

## 2. Gắn function

1. Trong distribution → **Behaviors**, chọn behavior mặc định `*` → **Edit**.
2. Ở **Function associations**, chọn **CloudFront Functions**, sự kiện **Viewer request** và function `btb-spa-rewrite`; lưu.
3. Behavior `/api/*` không gắn function.

![Gắn function vào behavior](/images/5-Workshop/5.10-CloudFront-DNS/5.10.5-SPA-Rewrite-Function/5.10.5-step-2.png)

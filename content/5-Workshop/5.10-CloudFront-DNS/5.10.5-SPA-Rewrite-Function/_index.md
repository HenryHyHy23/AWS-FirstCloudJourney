---
title: "SPA rewrite function"
weight: 5
chapter: false
pre: " <b> 5.10.5. </b> "
---

## 1. Create the function

1. Open **CloudFront → Functions → Create function**. Name it `btb-spa-rewrite` and select runtime `cloudfront-js-2.0`.
2. In **Build**, replace the sample code with:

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

3. Choose **Save changes** → **Publish → Publish function**.

![Create and publish the function](/images/5-Workshop/5.10-CloudFront-DNS/5.10.5-SPA-Rewrite-Function/5.10.5-step-1.png)

## 2. Associate the function

1. In the distribution → **Behaviors**, select the default `*` behavior → **Edit**.
2. Under **Function associations**, select **CloudFront Functions**, the **Viewer request** event, and function `btb-spa-rewrite`; save.
3. Leave the function unassociated with `/api/*`.

![Associate the function](/images/5-Workshop/5.10-CloudFront-DNS/5.10.5-SPA-Rewrite-Function/5.10.5-step-2.png)

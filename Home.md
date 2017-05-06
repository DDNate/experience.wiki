### 自定义属性
[基础篇](http://955.cc/BVt4n)
[使用篇](http://955.cc/BVkjK)

#### 示例
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CUSTOM CSS</title>
  <style>
    :root {
      --theme-color: green;
    }
    .foo {
      --theme-color: gray;
    }
    .title {
      color: var(--theme-color, red);
    }
  </style>
</head>
<body>
  <div class="foo">
    <div class="title">hello,foo</div>
  </div>
  <div class="title">hello,world</div>
</body>
</html>
```
# highlight text

## run
```javascript
// highlight text
language_template_generate_highlight_text.run();
```

## config

### lt-highlight-text 标记文本。

- 必须参数。
  - 需要包含一个需要被高亮的文本，只要适配到就会被高亮标记（默认为 bold 加粗）。

### lt-highlight-text__style 加粗风格。

- 非必要参数。
  - 默认为 bold 加粗。
- 参数列表
  - bold: 加粗
  - mark: 高亮
  - underline: 下划线
  - h1: h1 加粗
  - h2: h2 加粗
  - h3: h3 加粗
  - h4: h4 加粗
  - h5: h5 加粗
  - h6: h6 加粗

### lt-highlight-text__regex 文本适配正则。

- 非必要参数。
  - 默认为搜索任何匹配文本。
- 参数规则
  - 和 javascript 正则一致。

## code example

- 并不局限于 `<div></div>`。也可以是 `<a></a>` 或 `<span></span>` 等。

```html
<!-- default: 适配任何相同文本（不区分大小写）。 -->
<div 
    lt-highlight-text="value"
></div>
```

```html
<!-- 适配词汇前后有空格的文本，并且加粗（默认就是加粗，可以不用定义。）。 -->
<div
    lt-highlight-text="value" 
    lt-highlight-text__style="bold" 
    lt-highlight-text__regex="\\b__VALUE__\\b"
></div>
```

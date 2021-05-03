## XSS

### XSS Basic
- 反射型 / Reflected XSS
- 儲存型 / Stored XSS
- DOM Based XSS

### Event Handler
- `<svg/onload=alert(1)>`
- `<img src=# onerror=alert(1)>`
- `<input onfocus=alert(1)>`

### javascript: Scheme
- `<a href="javascript:alert(1)">Click Me</a>`
- `location.replace("javascript:alert(1)");`

### 現代框架的 data binding

以 React.js 來說，都會使用 `{}` 來做 data-binding
因此對於輸入有基本的跳脫機制，防止 XSS
但對於動態屬性綁定（dynamic attribute values）並沒有這項保護，因此有可能產生 XSS

example:

```jsx
<form action={data}></form>
```
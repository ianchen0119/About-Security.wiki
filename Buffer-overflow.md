### Example code

```c=
#include <stdio.h>
int main(){
  char buffer[8];
  gets(buffer)
  puts(buffer)
  return 0;
}
```

### Stack Canary 保護機制
在 buffer 的下方放置隨機字串，避免 overflow 時損壞重要的資料。
此外， Stack Canary 會在程式執行後檢查該隨機字串的內容是否有變，如果變動了就代表有 bufferoverflow 的問題。
如果要關閉 Canary ，需要在編譯時加入 `-fno-stack-protector` 。
```
gcc -fno-stack-protector -o test main.c
```

### 改用 read()
比起沒有保護機制的 `gets` ， `read()` 能夠指定最大輸入長度，有效的避免了 bufferoverflow 的潛在疑慮。
```c=
 ssize_t read(int fd, void *buf, size_t count);
```
> 注意! 最大輸入長度必須小於或等於 buffer 的大小。
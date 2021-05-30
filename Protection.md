## 檢查保護機制

![](https://blog-1252049492.cos.ap-hongkong.myqcloud.com/img/checksec.png)

使用 gdb 執行目標程式後，輸入:
```shell=
checksec
```
即可查看該程式啟用了哪些保護機制。
### CANARY
```
+-----------+
|   ...     |
+-----------+
|  buffer   |
+-----------+
|   ...     |
+-----------+
|  Canary   |
+-----------+
| Saved rbp |
+-----------+
| ret addr  |
+-----------+
```

在 buffer 的下方放置隨機字串，避免 overflow 時損壞重要的資料。
此外， Stack Canary 會在程式 return 之前檢查該隨機字串的內容是否有變，如果變動了就代表有 bufferoverflow 的問題，此時該程式就會 `abort` 。
如果要關閉 Canary ，需要在編譯時加入 `-fno-stack-protector` 。
```
gcc -fno-stack-protector -o test main.c
```
### FORTIFY

### NX
NX 又稱為 Data Execution Prevention (DEP) ，主要用來防範注入惡意 shellcode 的問題。
基本上， NX 就是讓:
- 可寫的區段不可執行
- 可執行的區段不可寫
所以在解 shell code 類型的題目時需要關閉 NX :
```shell=
gcc -z execstack -o test test.c
```
### PIE

### RELRO
- disabled: 歡迎光臨 Myfone :3
- partial: 僅 .got.plt 可寫， Linkmap 不可寫
- full: [READ-ONLY]

RELRO 的關閉方式:
```shell=
gcc -z norelro -o test test.c
```
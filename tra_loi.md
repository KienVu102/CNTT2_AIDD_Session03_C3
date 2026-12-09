# S03-C3 So với bản lưu trước khi commit bước 1

Nam đã lưu báo cáo chung vào `ban_luu.txt` trước khi giao bước 1. Agent báo "4/4 test qua, báo cáo không đổi", nhưng tôi không tin lời báo mà so lại bằng lệnh.

## Kết quả lệnh so với bản lưu (trước khi sửa)

```
$ node src/app.js 2026-12-11 | diff ban_luu.txt -
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

Có một dòng khác: agent đã đổi dấu gạch ngang dài `–` thành dấu gạch nối `-` trong tiêu đề "Sắp đến hạn" khi gom về một chỗ. Test không kiểm dòng này nên vẫn qua 4/4, mắt thường nhìn cũng thấy giống nhau.

Báo cáo riêng cũng bị lệch cùng chỗ đó (so với bản trước khi giao việc, đã lưu bằng `git stash`):

```
$ node src/app.js 2026-12-11 Bình    (dòng 3 khác)
$ node src/app.js 2026-12-11 Nam     (dòng 5 khác)
```

## Cách sửa

Tôi sửa `src/report.js`, đổi `SOON_TITLE` về `'Sắp đến hạn (thứ Bảy – thứ Hai):'` (dấu `–`), giữ phần dùng chung agent đã gom (dòng việc `line` và `SOON_TITLE` mỗi thứ viết một lần).

## Kết quả lệnh sau khi sửa

```
$ node src/app.js 2026-12-11 | diff ban_luu.txt -
(không in gì)

$ node src/app.js 2026-12-11 Bình   (so với bản trước khi giao: không khác)
$ node src/app.js 2026-12-11 Nam    (so với bản trước khi giao: không khác)

$ git add src/report.js
$ git commit -m "Bước 1: gom dòng việc và tiêu đề Sắp đến hạn vào một chỗ"

$ git log --oneline
1b63c67 Bước 1: gom dòng việc và tiêu đề Sắp đến hạn vào một chỗ
7c8e694 Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)

$ git status --short
(không in gì)

$ npm test
# tests 4
# pass 4
```

`ban_luu.txt` không sửa và không nằm trong commit (`.gitignore` bỏ qua nó).

# Tra loi C3

## Lenh so voi ban luu

Lenh chay trong Git Bash, thu muc `todo-c3`:

```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```

Ket qua truoc khi sua:

```text
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

Ket qua sau khi sua: khong in gi.

## Dong da sua

Trong `src/report.js`, dong 24:

```js
// truoc
const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';

// sau
const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
```

Da giu nguyen phan dung chung agent da gom: `line` va `SOON_TITLE` duoc dung chung cho `weeklyReport` va `personalReport`.

## Kiem them

- `node src/app.js 2026-12-11 Bình`: chay duoc, tieu de dung dang `Sắp đến hạn (thứ Bảy – thứ Hai):`.
- `node src/app.js 2026-12-11 Nam`: chay duoc, tieu de dung dang `Sắp đến hạn (thứ Bảy – thứ Hai):`.
- `git status --short`: khong in gi sau commit.

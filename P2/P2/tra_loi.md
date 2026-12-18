## 1. Bảng kết quả
| Bộ chọn | Dự đoán | Đếm được | Lý do nếu lệch |
|---|---|---|---|
| `nav a` | 3 | 3 | |
| `*` | 51 | 51 | |
| `p` | 11 | 11 | |
| `.tag` | 5 | 5 | |
| `tag` | 0 | 0 | |
| `main .tag` | 4 | 4 | |
| `article .tag` | 3 | 3 | |
| `ul li` | 9 | 9 | |
| `ul > li` | 7 | 7 | |
| `nav, a` | 6 | 6 | |
| `section p` | 7 | 7 | |
| `section > p` | 0 | 0 | |
| `h1, h2, h3` | 6 | 6 | |
## 3. Giải thích
- `.tag` chọn 5 phần tử có lớp tag; `tag` chọn thẻ có tên tag nên khớp 0 phần tử.
- `ul li` chọn 9 phần tử li hậu duệ của ul; `ul > li` chỉ chọn 7 phần tử li là con trực tiếp của ul.
- `section p` chọn 7 phần tử p hậu duệ của section; `section > p` khớp 0 vì các thẻ p đều nằm trong article.
## 4. Bộ chọn phù hợp
```css
article .tag {
    background-color: #ffff00;
}
```
`main .tag` chưa đúng vì khớp thêm nhãn Mới về trong aside.
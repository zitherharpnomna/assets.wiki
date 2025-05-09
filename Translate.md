# Quy tắc
1. Cấu trúc dữ liệu
- Đảm bảo mỗi `key` chỉ chứa một từ duy nhất.
```json
{
    "a dua": "阿誽"
}
```
> Không dùng các ký tự đặc biệt để phân cách các từ với nhau trong `key` bằng bất cứ hình thức nào.
- Với các cặp giá trị có chung `value`, tạo ra từng cặp khóa với mỗi `value` tương ứng.
```json
{
    "a hành ác nghiệt": "阿衡惡業",
    "a hoành ác nghiệp": "阿衡惡業",
    "a hành ác nghiệp": "阿衡惡業",
    "a hoành ác nghiệt": "阿衡惡業"
}
```
- Với các trường hợp đồng âm dị nghĩa, sử dụng dấu `,` để phân cách các giá trị trong `value`.
```json
{
    "sách": "冊,索,策"
}
```
2. Quy tắc chính tả
- Sử dụng đánh dấu kiểu mới, không dùng đánh dấu kiểu cũ.
> Sử dụng `òa`, `ùy` thay vì `òa`, ùy`
- Sử dụng `y` trong trường hợp nó đại diện cho một từ độc lập hoàn chỉnh, các trường hợp khác sử dụng phải dùng `i`.
```json
{
    "hy lạp": "希臘", // SAI ×
    "hi lạp": "希臘", // ĐÚNG √
}
```
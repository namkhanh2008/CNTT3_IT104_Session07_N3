| Phần tử | position | Điểm tựa |
|---|---|---|
| Nút `.call-button` | `fixed` | Khung nhìn |
| `header` | `sticky` | Khung nhìn (`top: 0`) |
| Nhãn `.new-tag` | `absolute` | Thẻ `.menu-item` (`relative`) |

**Vì sao bỏ `z-index` thì nút bị đè:** `fixed` chỉ quyết định vị trí, không quyết định lớp trên dưới. Nút và thẻ món (`relative`) đều có `z-index: auto` nên được vẽ theo thứ tự trong HTML. Nút đứng trước `main`, nên thẻ món vẽ sau và đè lên nút.
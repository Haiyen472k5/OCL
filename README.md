# Phân tích và mở rộng TOCL+ — Scope cho thuộc tính sự kiện trên UML/OCL bằng filmstripping

Mã nguồn, kịch bản SOIL và hướng dẫn tái hiện thực nghiệm của báo cáo **Dự án công nghệ**:

> **Phân tích và mở rộng TOCL+ — Scope cho thuộc tính sự kiện trên UML/OCL bằng filmstripping**
> Nguyễn Thị Hải Yến (23021756, K68I-CS2), Trường Đại học Công nghệ – ĐHQGHN, 2026.
> Giảng viên đánh giá: PGS.TS. Đặng Đức Hạnh.

Báo cáo kiểm tra lại các luật dịch TOCL+ → OCL trong bài báo *On Specifying and Verifying OCL Temporal Properties* (Dang et al., RIVF 2025). Repo này chứa:

- một filmstrip model viết tay cho case study **TrafficLight**, chạy trên công cụ **USE**;
- các kịch bản phản ví dụ để kiểm chứng giả thuyết H1, H2, H4;
- các luật dịch đã sửa (1', 2', 3', 5'), trong đó luật đếm 3' có thêm ba **scope**: *globally*, *from now*, *after Q until R*.

Luật gốc và luật sửa được đặt trong cùng một model, nên có thể so sánh kết quả của chúng trên cùng một trace.

---

## 1. Nội dung repo

| File | Vai trò | Dùng với |
| --- | --- | --- |
| `TrafficLightFilmstrip.use` | Filmstrip model với **luật dịch gốc** TL1–TL3 (Listing 3 của bài báo) | K1, K2, K3 |
| `TrafficLightFilmstrip_fixed.use` | Model gốc, cộng thêm `after()`/`before()` và **luật dịch sửa đổi** `TL1_fix`–`TL3_fix` | K1, K2, K3, truy vấn scope |
| `trace_hinh1.soil` | **K1**: trace 3 bước `requestPass → switchPedLight → requestPass` (Hình 1 của báo cáo) | cả hai model |
| `h1_hai_den.soil` | **K2**: hai đèn A, B, chỉ đèn B được gọi `switchPedLight` — kiểm chứng **H1** | cả hai model |
| `h2_h4.soil` | **K3**: trace 4 bước, `switchPedLight` được gọi 2 lần — kiểm chứng **H2**, **H4**; tự chạy `check -d` và 8 truy vấn (a)–(h) | cả hai model |
| `truyvan_scope.soil` | 8 truy vấn (i)–(p) kiểm tra **luật 3'** (ba scope) và **luật 5'** trên trace K3 | chỉ `_fixed` |
| `hinh1.olt` | Layout object diagram cho K1 | `trace_hinh1.soil` |
| `hinh3.olt` | Layout object diagram cho K2 | `h1_hai_den.soil` |

### Cấu trúc filmstrip model

```
Snapshot ──PredSnapshot──> OpC ──SuccSnapshot──> Snapshot
   │                        ├─ requestPass_ButtonOpC       (aSelf : Button)
   │                        ├─ switchPedLight_TrafficLightOpC (aSelf : TrafficLight)
   │                        └─ switchCarLight_TrafficLightOpC (aSelf : TrafficLight)
   ├─ trafficLight : TrafficLight[*]   (id, requested, pedLight)
   └─ button       : Button[*]         (id)   ──Controls──> light : TrafficLight
```

- Mỗi `Snapshot` là một trạng thái của hệ thống. Mỗi object `OpC` là **một lần gọi operation**, nằm giữa pre-state (`pred()`) và post-state (`succ()`).
- Cùng một đối tượng thật có một bản sao ở mỗi snapshot. Các bản sao này có cùng `id`.
- `aSelf` là **receiver**, tức đối tượng nhận lời gọi, lấy từ bản sao ở pre-state.

### Nhóm ràng buộc trong model

| Nhóm | Invariant | Ý nghĩa |
| --- | --- | --- |
| (A) Cấu trúc | `uniqueIds`, `lightInSameSnapshot` | Trace hợp lệ |
| (B) Pre/post | `spl_*`, `rp_*`, `scl_*` | Pre/post của application model, viết thành invariant |
| (C) Luật gốc | `TL1`, `TL2`, `TL3` | Bản dịch TOCL+ → OCL theo bài báo |
| (D) Luật sửa | `TL1_fix`, `TL2_fix`, `TL3_fix` | Ràng buộc receiver (`op.aSelf.id = self.id`) và luật 5' cho `becomesTrue` (chỉ có trong `_fixed`) |

Ba ràng buộc TOCL+ của case study:

| | Context | TOCL+ | Ý nghĩa |
| --- | --- | --- | --- |
| TL1 | `TrafficLight` | `self.requested = true implies sometime isCalled(switchPedLight())` | Có yêu cầu thì sớm muộn đèn đi bộ được bật |
| TL2 | `TrafficLight` | `isCalled(switchPedLight()) implies becomesTrue(self.pedLight = #Green)` | Đèn vừa được bật thì vừa chuyển sang xanh |
| TL3 | `Button` | `isCalled(requestPass()) implies becomesTrue(self.light.requested = true)` | Nút vừa được bấm thì đèn của nó vừa nhận yêu cầu |

---

## 2. Yêu cầu

- **USE 7.5.0** (UML-based Specification Environment): <https://github.com/useocl/use>
- Java phiên bản mà USE 7.5.0 yêu cầu (xem README của USE)

Không cần plugin. Filmstrip model được viết tay để chạy trên bản USE chuẩn.

---

## 3. Cách chạy

Tải repo về một thư mục, ví dụ `C:/TOCL/`. Chú thích trong các file `.soil` đang dùng đường dẫn này.

### Cách 1: giao diện USE

1. Mở USE, chọn **File → Open specification…** và chọn `TrafficLightFilmstrip_fixed.use`.
2. Ở ô lệnh (shell) phía dưới, chạy một kịch bản:
   ```
   reset
   open C:/TOCL/h1_hai_den.soil
   check -d
   ```
3. Xem sơ đồ: **View → Create View → Object Diagram**. Chuột phải vào sơ đồ, chọn **Load layout…**, rồi chọn `hinh3.olt` (dùng `hinh1.olt` cho K1).

### Cách 2: dòng lệnh

```bash
use TrafficLightFilmstrip_fixed.use h2_h4.soil          # mở GUI, nạp model và chạy kịch bản
use -nogui TrafficLightFilmstrip_fixed.use h2_h4.soil   # chỉ dùng shell
```

**Lưu ý**
- Luôn chạy `reset` trước khi nạp kịch bản mới, để trạng thái cũ không lẫn vào.
- `check -d` in kết quả từng invariant (OK hoặc FAILED) kèm các object vi phạm.
- Lệnh `? <biểu thức>` đánh giá một biểu thức OCL trên trạng thái hiện tại.
- `truyvan_scope.soil` cần model `_fixed` (dùng `after()`/`before()`) và phải chạy **sau** `h2_h4.soil`.

---

## 4. Các kịch bản và kết quả mong đợi

Kết quả dưới đây là dự đoán lý thuyết trong báo cáo. Khi chạy trên USE 7.5.0, kết quả thực tế khớp với dự đoán: **16/16 truy vấn**, mỗi lần `check` dưới 0,1 s.

### K1 — trace của Hình 1 (`trace_hinh1.soil`)

```
s0 --requestPass--> s1 --switchPedLight--> s2 --requestPass--> s3
```

- Các ràng buộc cấu trúc, pre/post, TL2, TL3: **OK**.
- `TL1` (và `TL1_fix`) **FAILED tại `tl3`**: ở s3 có yêu cầu mới nhưng trace đã kết thúc. Đây là quan sát **O1**: thuộc tính liveness bị báo vi phạm chỉ vì trace hữu hạn. Vấn đề này để lại cho giai đoạn khóa luận.

### K2 — kiểm chứng H1 (`h1_hai_den.soil`)

```
s0: A0 (id 1, requested), B0 (id 2, requested)
s0 --switchPedLight(aSelf = B0)--> s1: A1 vẫn đỏ, B1 xanh
```

| Invariant | Đèn A (không được gọi) | Nhận xét |
| --- | --- | --- |
| `TL2` gốc | **FAILED tại A1** | Báo vi phạm nhầm: lời gọi trên B bị tính cho A |
| `TL1` gốc | Thỏa tại A0 | Chấp nhận nhầm: lời gọi trên B được coi là đã bật đèn A |
| `TL2_fix` | OK | Luật 1' chỉ xét lời gọi có `aSelf.id = self.id` |
| `TL1_fix` | **FAILED tại A** | Báo đúng: A có yêu cầu nhưng chưa từng được bật |

→ **H1 được xác nhận**: `isCalled` không ràng buộc receiver.

### K3 — kiểm chứng H2 và H4 (`h2_h4.soil`)

```
s0 --switchPedLight--> s1 --switchCarLight--> s2 --requestPass--> s3 --switchPedLight--> s4
```

Trace hợp lệ: `check -d` không có vi phạm. File tự chạy các truy vấn sau.

| Truy vấn | Nội dung | Mong đợi |
| --- | --- | --- |
| (a) | Số lần gọi `switchPedLight` thật trong trace | 2 |
| (b) | Số đếm theo luật 3 tại từng snapshot | Mỗi snapshot chỉ 0 hoặc 1 |
| (c) | "at least 2 times" theo luật 3 đúng ở snapshot nào không | false |
| (d) | "at most 1 times" theo luật 3 đúng ở mọi snapshot | true (dù trace có 2 lần gọi) |
| (e) | `s0.pred()` | undefined (`null`) |
| (f) | `previousObject` của `tl0` theo luật 5 | undefined |
| (g) | `becomesTrue(pedLight = #Red)` tại s0 theo luật 5 | Phụ thuộc cách USE xử lý `null` |
| (h) | `becomesTrue(pedLight = #Green)` tại s1 | true |

→ **H2 được xác nhận**: luật 3 chỉ đếm lời gọi trong một bước chuyển (c, d). **H4 được xác nhận**: tại snapshot đầu, kết quả phụ thuộc cách xử lý `null` (e–g).

### Luật sửa 3' và 5' (`truyvan_scope.soil`, chạy tiếp sau K3)

| Truy vấn | Luật / scope | Mong đợi |
| --- | --- | --- |
| (i) | 3', globally: số lần gọi `switchPedLight` trên đèn id 1 | 2 |
| (j) | 3', `at most 1 times` globally | false (phát hiện đúng 2 lần gọi) |
| (k) | 3', from now tại s0: `at least 2 times` | true |
| (l) | 3', from now tại s3: `at least 2 times` | false |
| (m) | 3', cửa sổ *after requestPass until switchCarLight* | `Set{s3, s4}` |
| (n) | 3', `at most 1 times` trong cửa sổ (m) | true |
| (o) | 5', `becomesTrue(pedLight = #Red)` tại s0 | false (chưa có bước chuyển nào) |
| (p) | 5', `becomesTrue(pedLight = #Green)` tại s1 | true |

### Tổng hợp

| Giả thuyết | Kiểm chứng bằng | Kết quả |
| --- | --- | --- |
| H1 — `isCalled` không ràng buộc receiver | K2 | Xác nhận |
| H2 — bounded quantifier chỉ đếm trong một snapshot | K3 (a)–(d) | Xác nhận |
| H3 — nối điều kiện tham số bằng `or` thay vì `and` | Phân tích cấu trúc luật (case study không có operation có tham số) | Chưa kiểm chứng bằng thực nghiệm |
| H4 — `becomesTrue` tại s0 phụ thuộc xử lý `null` | K3 (e)–(h) | Xác nhận |

---

## 5. Luật dịch sửa đổi (tóm tắt)

| Luật | Sửa gì |
| --- | --- |
| **1'** `isCalled` | Thêm điều kiện receiver: `op.aSelf.id = self.id` |
| **2'** tham số | Nối điều kiện trên từng tham số bằng `and`: `(C1) and … and (Cn)` |
| **3'** đếm có scope | Đếm trên tập snapshot của scope thay vì một snapshot: globally = cả trace; from now = `self.after()`; after Q until R = các snapshot sau một lần Q và trước khi gặp R |
| **5'** `becomesTrue` | Yêu cầu `s.pred() <> null`; P sai ở bản sao trước và đúng ở bản sao hiện tại |

Chi tiết và lập luận cho từng luật nằm ở Chương 5 của báo cáo.

---

## 6. Tài liệu tham khảo chính

1. D.-H. Dang, H.-L. Le, D.-Q. Nguyen, M.-H. Dinh, "On Specifying and Verifying OCL Temporal Properties," *RIVF 2025*, IEEE, pp. 992–997. doi: [10.1109/RIVF68649.2025.11365026](https://doi.org/10.1109/RIVF68649.2025.11365026)
2. F. Hilken, L. Hamann, M. Gogolla, "Transformation of UML and OCL Models into Filmstrip Models," *ICMT 2014*, LNCS 8568, Springer, pp. 170–185.
3. M. B. Dwyer, G. S. Avrunin, J. C. Corbett, "Patterns in Property Specifications for Finite-State Verification," *ICSE 1999*, ACM, pp. 411–420.
4. USE – UML-based Specification Environment: <https://github.com/useocl/use>

# Báo cáo lỗi CI Verifier ngày 19/11/2026

**Phạm vi:** PR từ `c/test-fuji-handoff` vào `build`. Log GitHub Actions ghi nhận bước build và test TypeScript dừng ở `@agentpay/verifier#test`. Bản chỉnh workflow đã đạt khi chạy local. Kết quả GitHub Actions trên bản chỉnh còn chờ xác nhận.

## Hiện tượng và ảnh hưởng

| Mục | Kết quả |
|---|---|
| Test lỗi | `test/runtime.test.ts` dòng 389, ca `uses real worker checks for signed seller data`. |
| Kỳ vọng | `outcome: 2` (`FAIL`), `reasonCode: 11` (`CHECK_EQUALS`). Seller ký dữ liệu hợp lệ về cấu trúc nhưng gửi `ok: false`, trong khi Spec yêu cầu `ok: true`. |
| Thực tế | `outcome: 3` (`INCONCLUSIVE`), `reasonCode: 21` (`VERIFIER_ERROR`). |
| Kết quả job | Verifier đạt 47/48 test. Turbo báo 22/24 task thành công và trả mã thoát 1. |

Nguồn đối chiếu gồm log CI do người dùng cung cấp, [test Verifier](../packages/agentpay-verifier/test/runtime.test.ts) và [mã kết quả trong core](../packages/agentpay-core/src/constants.ts).

## Lỗi xuất phát từ đâu

Ca kiểm thử chuyển dữ liệu Seller đã ký cho **worker kiểm định thật**. Worker phải chạy JSON Schema trước rồi mới kiểm `equals`. Runner có ngân sách **500 ms cho từng phép kiểm** và **2.000 ms cho cả lượt**, gồm cả thời gian đợi worker báo sẵn sàng. Nếu worker hoặc phép kiểm gặp lỗi, runner có thể quy về `INCONCLUSIVE / VERIFIER_ERROR`. Vì vậy mã 21 xác nhận quá trình kiểm định không đưa ra kết quả `CHECK_EQUALS`, nhưng không chỉ ra chính xác bước bị lỗi. [Worker runner](../packages/agentpay-verifier/src/checks/runner.ts) · [Kết quả khi Verifier lỗi](../packages/agentpay-verifier/src/checks/types.ts)

**Giả thuyết có bằng chứng nhất là test nhạy với tải song song.** Workflow cũ để Turbo chạy nhiều package cùng lúc. Worker mới phải khởi tạo và biên dịch JSON Schema bằng AJV trong lúc runner vẫn áp ngân sách thời gian. Ca lỗi đạt khi chạy riêng trên máy local, cả bộ Verifier cũng đạt 48/48. Lượt chạy toàn bộ song song tại local còn gặp một lần demo Anvil báo settle chưa xác nhận, trong khi ca demo đó chạy riêng thì đạt. Những quan sát này phù hợp với tải cạnh tranh. Log CI chưa đủ để kết luận worker chậm khởi tạo, phép kiểm vượt deadline hay worker gặp lỗi khác. [Biên dịch schema](../packages/agentpay-verifier/src/checks/jsonSchema.ts)

Diff của PR so với `origin/build` trước bản chỉnh không có thay đổi trong package Verifier. Vì vậy chưa có bằng chứng quy lỗi cho logic Buyer hoặc Scorer trong PR.

## Cách khắc phục

Giới hạn nhóm Turbo ở **hai task song song**, đưa test Verifier ra bước riêng và chạy lần lượt các file Vitest của Verifier. Turbo vẫn build Verifier vì E2E cần package này. Giữ nguyên assertion `FAIL / CHECK_EQUALS` và ngân sách kiểm định của dịch vụ, đồng thời tiếp tục chạy ca ngắt worker ở mốc 500 ms. [Workflow đã chỉnh](../.github/workflows/ci.yml)

```sh
pnpm turbo run test --concurrency=2 --filter='./packages/agentpay-*' --filter='./demo/*' --filter='!@agentpay/verifier'
pnpm --filter @agentpay/verifier test --no-file-parallelism
```

## Test đã chạy

- Ca `uses real worker checks for signed seller data` chạy riêng và đạt.
- Workflow chỉnh lại chạy local trên Windows với Anvil và Edge headless. Turbo đạt **23/23 task**, bước Verifier đạt **48/48 test**, gồm cả ca ngắt worker theo deadline.
- Lượt Turbo local dùng thêm `--env-mode=loose` để truyền đường dẫn Anvil và Edge, cùng `--force` để chạy lại mà không dùng cache.

## Điều kiện xác nhận trên PR

Bản chỉnh nằm trên `c/fix-verifier-ci`, tách từ `c/test-fuji-handoff`. Để xác nhận trên PR vào `build` hiện tại, đưa commit fix vào head `c/test-fuji-handoff` và đợi cả bước Turbo lẫn bước Verifier riêng xanh trên **cùng SHA**. Workflow CI chạy theo base `build` hoặc `agentpay`. Một lượt rerun của workflow cũ có thể qua nếu lỗi gián đoạn, nhưng lượt đó chưa xác nhận hiệu quả của bản chỉnh.

Nếu mã 21 vẫn xuất hiện sau khi chạy riêng, tái hiện bằng bước Verifier trên runner Linux và ghi loại lỗi cùng thời gian từ lúc tạo worker đến lúc `ready` và hoàn thành từng phép kiểm. Các mốc này phân biệt chậm khởi tạo, hết ngân sách kiểm và lỗi thực thi. Chỉ ghi ID phép kiểm, giai đoạn và thời lượng để tránh đưa payload hoặc chữ ký vào log.

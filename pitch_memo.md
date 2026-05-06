# TynaAI — Investor One-Pager
**Seed Round | Tháng 05/2026**
**Nguyễn Tuấn Khanh | tuankhanh@tynaai.vn**

---

## The Hook

> Nhà đầu tư Việt Nam mất trung bình **34% tài sản** trong mỗi cuộc khủng hoảng — không phải vì chọn sai cổ phiếu, mà vì không biết danh mục của mình đang tập trung rủi ro ở đâu. TynaAI là cỗ máy cảnh báo sớm duy nhất tại Việt Nam dùng toán học định lượng để nhìn thấy thảm họa trước khi nó xảy ra.

---

## Problem

4 triệu nhà đầu tư chứng khoán cá nhân tại Việt Nam đang quản lý danh mục bằng cảm tính và Excel. Hai vấn đề cốt lõi:

**Đa dạng hóa giả tạo:** 80% nhà đầu tư cá nhân tin danh mục họ đã đủ đa dạng — nhưng khi khủng hoảng xảy ra (COVID-19 tháng 3/2020, VN-Index giảm 35% trong 6 tuần), toàn bộ tài sản cùng lao dốc vì tương quan thực sự gần 1.0. Họ không có công cụ để phát hiện điều này trước.

**Mù trước rủi ro hệ thống:** Sharpe Ratio, Beta, Correlation Matrix — những thứ mà bất kỳ quỹ chuyên nghiệp nào cũng dùng hàng ngày — hoàn toàn nằm ngoài tầm với của nhà đầu tư cá nhân vì không có ai giải thích bằng ngôn ngữ bình dân.

---

## Solution

**TynaAI = Quantitative Risk Coach chạy 24/7, chi phí bằng 1 tách cà phê/ngày.**

Ba tính năng cốt lõi trong MVP:

**1. Scenario Simulator:** Upload danh mục → hệ thống chạy giả lập qua các biến cố lịch sử (COVID-19, khủng hoảng 2022) bằng Correlation Distance metric → người dùng thấy mức lỗ tối đa thực sự, không phải con số lý thuyết.

**2. Quantitative Heatmap:** Dashboard tương quan tài sản real-time. Khi một tài sản bắt đầu "hội tụ" với phần còn lại của danh mục, hệ thống cảnh báo trước khi rủi ro tập trung.

**3. AI Risk Narrator:** LLM chuyển đổi các chỉ số khô khan (Sharpe 0.73, Beta 1.2, Correlation 0.89) thành báo cáo ngôn ngữ bình dân — giải thích ý nghĩa thực tế và gợi ý hành động cụ thể.

---

## Traction

- **12 customer interviews** (nhà đầu tư cá nhân HCM): 9/12 xác nhận đã từng "bị lỗ bất ngờ" dù nghĩ danh mục đã đa dạng → Problem validated.
- **Willingness to pay:** 10/12 cho biết sẵn sàng trả 10–15 USD/tháng nếu sản phẩm giúp tránh được 1 lần cut loss sai (~500K–1M VND thiệt hại).
- **Waiting list:** 47 người đăng ký nhận báo cáo rủi ro qua Wizard-of-Oz test (landing page + email thủ công).
- **PMF signal:** Target Sean Ellis Test > 40% "rất thất vọng" nếu TynaAI ngừng hoạt động.

---

## Market

| | |
|---|---|
| **TAM** | ~4M nhà đầu tư chứng khoán cá nhân tại Việt Nam (UBCK 2024) |
| **Target segment** | ~500K active investors có kiến thức toán học cơ bản, quan tâm đến quản trị rủi ro |
| **Beachhead** | CFA candidates + quant-lite investors tại HCM & Hà Nội |

---

## Business Model

**Hybrid Pricing** (Base fee + Overage) — bảo vệ margin trước power users.

| Tier | Giá | Target |
|---|---|---|
| Free | 0 | Onboarding, tạo habit |
| Pro | 299,000 VND/tháng | Individual investors |
| Pro+ | 599,000 VND/tháng | Heavy users, unlimited simulations |

**Unit Economics (Base Case):**
- LTV/CAC = **4.0x** (vượt ngưỡng VC 3x)
- CAC Payback = **8.9 tháng** (dưới ngưỡng 12 tháng)
- Gross Margin = **67%** (AI product benchmark)

---

## Why Now

1. **Thị trường chứng khoán VN tăng trưởng nóng:** Số tài khoản mới tăng 35% YoY (2023–2024) — đa phần là người trẻ thiếu kinh nghiệm quản trị rủi ro.
2. **AI cost đã đủ rẻ:** API cost 2026 thấp hơn 10x so với 2022 — mô hình định lượng + LLM giờ mới khả thi về kinh tế.
3. **Zero incumbent:** Không có công cụ nào tại Việt Nam kết hợp quant finance + AI narrative cho retail investors. TradingView chỉ charting. SSI/VPS chỉ execution. Không ai dạy người dùng hiểu rủi ro.

---

## Moat

**Không phải tech moat — là data + habit moat.**

- Correlation Distance methodology được fine-tune trên dữ liệu lịch sử chứng khoán Việt Nam (không áp công thức thị trường Mỹ lên VN-Index).
- Mỗi lần user upload danh mục và nhận insight, hệ thống học thêm về behavior của nhà đầu tư VN → dataset độc quyền theo thời gian.
- Switching cost: Sau 3 tháng dùng, toàn bộ lịch sử danh mục và báo cáo của user nằm trong TynaAI → rào cản rời đi cao.

**Differentiator vs OpenAI/ChatGPT:** ChatGPT không có dữ liệu giá thực tế Việt Nam, không chạy được scenario simulation theo lịch sử VN-Index, không tích hợp được với dữ liệu portfolio cá nhân. TynaAI = domain-specific + data-connected.

---

## Team

| | |
|---|---|
| **Nguyễn Tuấn Khanh** — CEO/Product | Background tài chính định lượng, 3 năm đầu tư cá nhân, hiểu pain point từ bên trong |
| **[Tech Co-founder]** | Đang tìm kiếm — ưu tiên background quant/fintech hoặc ML engineer |

*Điểm yếu thành thật: Chưa có CTO. Đây là rủi ro lớn nhất và là lý do vốn seed ưu tiên cho việc hire đúng người.*

---

## The Ask

**Gọi 2,500,000,000 VND (~100,000 USD) Seed Round**

| Allocation | % | VND |
|---|---|---|
| MVP Build (4 tháng lương team) | 32% | 800,000,000 |
| Hire Tech Co-founder / Senior Dev | 36% | 900,000,000 |
| Marketing & Early Adopter Acquisition | 20% | 500,000,000 |
| Infrastructure & Operations | 12% | 300,000,000 |

**Milestone trong 12 tháng:**
- Tháng 1–4: Build MVP + acquire 500 beta users (Wizard-of-Oz → Product)
- Tháng 5–8: PMF validation — Sean Ellis Test > 40%, Retention D30 > 25%
- Tháng 9–12: Scale lên 2,000 paying users, MRR đạt 598,000,000 VND

**Runway:** 15 tháng ngay cả trong Pessimistic scenario.

---

## One Last Thing

> Khi thị trường sụp đổ lần tới — và nó chắc chắn sẽ sụp đổ — người dùng TynaAI sẽ là người duy nhất trong group chat không hoảng loạn. Vì họ đã nhìn thấy kịch bản này từ 6 tháng trước.
>
> **Đó là sản phẩm chúng tôi đang build. Và đó là lý do chúng tôi cần bạn.**

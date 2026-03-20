# GoClaw — Hệ thống AI Agents dành cho Doanh nghiệp

> NLB Webinar Series — 2026
> Speaker: Duy Nguyen — Founder, NLB | Creator, GoClaw

---

## Slide 1: Title

**GoClaw**
Hệ thống AI Agents dành cho Doanh nghiệp

- Kiến trúc
- Bảo mật
- Multi-tenant
- Production-ready

---

## Slide 2: Câu chuyện đằng sau — 3 lần đổi tên, 1 hành trình

| Giai đoạn | Tên | Ghi chú |
|-----------|-----|---------|
| ~12/2025 | **Clawdbot** | Phiên bản đầu tiên |
| Chuyển tiếp | **Moltbot** | Giai đoạn chuyển tiếp |
| Hiện tại | **OpenClaw** | Open source |

> **Biết từ Clawdbot (12/2025)** — nhưng không dám giới thiệu hay áp dụng trong doanh nghiệp.
> Lý do: lường trước quá nhiều rủi ro về bảo mật, kiểm soát, và vận hành.

---

## Slide 3: Bối cảnh — AI Agents đang bùng nổ, nhưng DN chưa sẵn sàng

### Số liệu thị trường

| Metric | Giá trị | Nguồn |
|--------|---------|-------|
| Quy mô thị trường 2025 | **$7.6B** | Deloitte, Gartner |
| CAGR 2026–2030 | **~50%** | Gartner |
| DN sẽ tích hợp AI Agent vào 2026 | **80%** | IDC |

### Cảnh báo bảo mật

| Metric | Giá trị |
|--------|---------|
| Chuyên gia xác định agentic AI là vector tấn công #1 năm 2026 | **48%** |
| DN có kiểm soát bảo mật đặc thù cho AI agents | **34%** |

Nguồn: Deloitte, Gartner, Dark Reading, OWASP

---

## Slide 4: Agents of Chaos — Chuyện thật 100%

> 38 nhà nghiên cứu từ Harvard, MIT, Carnegie Mellon triển khai 5 AI agents trong môi trường thực. Trong 2 tuần, agents phá hủy mail server, rò rỉ dữ liệu nhạy cảm, và rơi vào vòng lặp vô hạn 9 ngày.
>
> — "Agents of Chaos", arxiv 2602.20021 (02/2026)

**Tags:** RED-TEAMING THỰC NGHIỆM | 5 AGENTS | 2 TUẦN | MÔI TRƯỜNG THỰC

### 3 sự cố nghiêm trọng

1. **Phá hủy Mail Server** — Agent bị social engineering → quyết định phá hủy cả mail server thay vì cảnh báo
2. **Rò rỉ SSN** — Đổi "share" → "forward", agent vui vẻ gửi dữ liệu nhạy cảm cho người lạ
3. **Infinite Loop 9 ngày** — 2 agents giao việc qua lại suốt 9 ngày, đốt 60,000 tokens không ai biết

---

## Slide 5: Nguyên nhân gốc rễ — Lỗi kiến trúc, không phải lỗi AI

Tất cả sự cố trên đều chạy trên nền tảng không có cơ chế kiểm soát từ đầu.
Không phân quyền. Không isolation. Không audit trail. Credentials để plaintext.

### 4 lỗi kiến trúc chính

| Lỗi | Hậu quả |
|-----|---------|
| Không phân quyền | Ai cũng truy cập mọi thứ |
| Không isolation | Agent chia sẻ bộ nhớ, file system |
| Không audit trail | Agent làm gì, ai ra lệnh? |
| Credentials plaintext | API keys bị khai thác trực tiếp |

---

## Slide 6: Giới thiệu GoClaw.sh

**GoClaw.sh** — AI Agent Gateway cho doanh nghiệp.
Viết lại hoàn toàn bằng Go. Security-by-default từ ngày đầu tiên.

> 80% kiến trúc được inspired từ OpenClaw — xây lại với Go cho enterprise-grade

### 4 trụ cột

| Trụ cột | Chi tiết |
|---------|---------|
| **Go Runtime** | Native concurrency, 4-lane scheduler |
| **Multi-Tenant** | PostgreSQL-backed, Identity Propagation |
| **5-Layer Security** | Defense-in-depth, Closed-by-default |
| **10+ Kênh** | Zalo OA/Personal, Telegram, Discord, Lark, Slack, WhatsApp, WebSocket |

### LLM Providers hỗ trợ (22+)

Anthropic Native | OpenAI-Compatible | Gemini | DeepSeek | MCP Protocol | OpenRouter | Perplexity | DashScope (Qwen) | Ollama | Groq | Mistral | xAI (Grok) | và nhiều hơn nữa

---

## Slide 7: Hai triết lý bảo mật — Open-by-Default vs. Closed-by-Default

### Open-by-Default (Mở hết → Khoá dần)

1. Mọi thứ đều được phép mặc định
2. Phát hiện rủi ro → từ từ khoá lại
3. Luôn có trường hợp chưa nghĩ tới

> ⚠️ Nguy hiểm: Bạn không thể khoá những gì bạn chưa biết cần khoá

### Closed-by-Default (Khoá hết → Mở dần) — GoClaw

1. Mọi thứ đều bị chặn mặc định
2. DN chủ động mở từng quyền cần thiết
3. Chỉ được phép những gì đã cho phép

> ✓ An toàn: Rủi ro chưa biết = mặc định bị chặn

---

## Slide 8: 5 Lớp Defense-in-Depth

Bypass 1 lớp → 4 lớp còn lại vẫn bảo vệ. Mỗi lớp hoạt động độc lập.

| Lớp | Tên | Chi tiết |
|-----|-----|---------|
| L1 | **Transport** | CORS, message size limits (512KB WS / 1MB HTTP), timing-safe auth, rate limiting |
| L2 | **Input** | Injection detection (6 patterns), null byte blocking, message truncation (32K default) |
| L3 | **Tool** | Shell deny (7 categories), SSRF protection (3-step + DNS pinning), path traversal, PathDenyable |
| L4 | **Output** | Credential scrubbing (static + dynamic regex), web content → EXTERNAL_UNTRUSTED_CONTENT tags |
| L5 | **Isolation** | Per-agent + Per-user workspace, Docker sandbox, AES-256-GCM encrypted credentials |

---

## Slide 9: Deep Dive — Tool Security (L3)

### Ngăn Agent phá hủy hệ thống — ngay từ mặc định

### Shell Deny Patterns — 7 loại blocked

```
// Destructive
✗ rm -rf, del /f, mkfs, dd if=

// System
✗ shutdown, reboot, poweroff

// Remote code exec
✗ curl | sh, wget -O - | sh

// Reverse shells & eval
✗ /dev/tcp/, nc -e, eval $()
```

> ✓ DN muốn cho phép lệnh nào → chủ động whitelist

### SSRF Protection — 3 bước chặn

1. **Blocked Hostnames** — localhost, *.local, *.internal, metadata.google.internal
2. **Private IP Ranges** — 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, IPv6
3. **DNS Pinning** — Resolve domain → check mọi resolved IP → cả redirects

> ✓ PathDenyable interface: .goclaw bị ẩn khỏi agent

---

## Slide 10: Chọn đúng công cụ — OpenClaw vs GoClaw

OpenClaw và GoClaw phục vụ hai bài toán khác nhau.
Nếu bạn đang dùng OpenClaw và thấy hữu ích, bạn không cần chuyển sang GoClaw.
GoClaw sinh ra để phục vụ doanh nghiệp — nơi có yêu cầu khác hẳn cá nhân.

### OpenClaw — Personal AI Assistant

- Personal AI assistant cực mạnh
- Tự do tuyệt đối, không bị giới hạn
- Nhanh, mở, dễ dùng
- Solo developer / cá nhân
- Không cần phân quyền hay audit
- **Triết lý:** Mở hết → khoá lại khi cần

### GoClaw — Enterprise AI Gateway

- Enterprise / Team / Tổ chức
- Phân quyền chặt, kiểm soát rõ ràng
- Multi-user, multi-department
- Dữ liệu nhạy cảm (KH, doanh thu)
- Production + compliance
- **Triết lý:** Khoá hết → mở dần theo nhu cầu DN

---

## Slide 11: So sánh chi tiết

| Tiêu chí | OpenClaw (Personal) | GoClaw (Enterprise) |
|----------|---------------------|---------------------|
| Triết lý | Open-by-default → khoá dần | Closed-by-default → mở dần |
| Ngôn ngữ | TypeScript (single-thread) | Go (native concurrency) |
| Multi-user | 1 user / 1 instance | Multi-tenant, concurrent |
| Bảo mật | Opt-in, cấu hình thủ công | 5-layer defense-in-depth |
| Bộ nhớ | Chung, không phân tách | Phân tách per-user |
| Credentials | Plaintext | AES-256-GCM encrypted |
| Tool Security | Không shell deny mặc định | 7 categories deny + SSRF 3-step |
| Audit / Trace | Không có | Full trace + span + OTLP export |

---

## Slide 12: Demo Live — Khởi tạo GoClaw Agent trong thời gian thực

### 5 bước demo

| Bước | Tiêu đề | Chi tiết |
|------|---------|---------|
| 1 | Setup | Config, PostgreSQL, environment |
| 2 | Tạo Agent | System prompt, tools, permissions |
| 3 | Kết nối LLM | Claude / GPT / Gemini provider |
| 4 | Chat thử | WebSocket RPC, real-time streaming |
| 5 | Xem Traces | Audit log, token tracking |

### Trải nghiệm GoClaw

- Quét QR hoặc click link để join group Telegram
- Link: https://t.me/+JS3g3N3w4hRiZTY1

---

## Slide 13: Key Takeaways

### Nhận thức rủi ro

AI agents triển khai sai kiến trúc = rủi ro bảo mật nghiêm trọng cho DN. Không phải lỗi AI model, mà là lỗi hệ thống bao quanh nó. "Agents of Chaos" từ 38 nhà nghiên cứu hàng đầu đã chứng minh.

### Khả năng ứng dụng

Với kiến trúc closed-by-default, defense-in-depth, multi-tenant — AI agents hoàn toàn có thể hỗ trợ DN từ CSKH, internal ops đến workflow automation mà không lo rò rỉ hay mất kiểm soát.

> Nhận thức để tìm giải pháp ứng dụng phù hợp tuỳ vào hoàn cảnh hiện tại — AI Agents là xu thế không thể tránh khỏi.

---

## Slide 14: CTA + Q&A

**Sẵn sàng triển khai AI Agents đúng cách?**

Liên hệ để được tư vấn kiến trúc & nhận demo riêng cho doanh nghiệp của bạn.

| Kênh | Link |
|------|------|
| Website | goclaw.sh |
| Community | nextlevelbuilder.io |
| 1-Click Deploy | tose.sh |

> **Active Development** — nhiều breaking changes.
> Dự kiến ra mắt chính thức: **Tháng 04/2026**

**Q&A** — Cảm ơn các bạn đã tham dự!

---

## Tham khảo & Nguồn

- **Agents of Chaos**: arxiv 2602.20021 (02/2026) — 38 researchers from Harvard, MIT, Carnegie Mellon
- **Số liệu thị trường**: Deloitte, Gartner, Dark Reading, OWASP, IDC
- **GoClaw Docs**: https://docs.goclaw.sh
- **OpenClaw**: https://github.com/openclaw (open-source project)
- **GoClaw Features** (verified via docs.goclaw.sh/llms.txt):
  - 22+ LLM providers supported (Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, DashScope, Ollama, Groq, Mistral, xAI, v.v.)
  - 11+ messaging channels (Telegram, Discord, Slack, WhatsApp, Zalo OA/Personal, Larksuite, WebSocket, Browser Pairing)
  - 33+ built-in tools organized by category
  - Agent personality system: 7 markdown files (SOUL.md, IDENTITY.md, AGENTS.md, TOOLS.md, USER.md, USER_PREDEFINED.md, BOOTSTRAP.md)
  - Agent Teams: lead/member agents, task board, delegation, inter-agent messaging
  - Advanced: Memory (pgvector), Knowledge Graph, Extended Thinking, Browser Automation, Media Generation, TTS, Scheduling, Heartbeat
  - Infrastructure: PostgreSQL 15+ with pgvector, Docker Compose (9 configs), Tailscale support
  - Observability: Full trace/span, Jaeger integration, OTLP export, built-in dashboard

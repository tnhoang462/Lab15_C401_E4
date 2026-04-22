# Lab 15 – Bank Operations Copilot
## Enterprise Readiness Review · AICB-P1 · Ngày Tổng Kết Phase 1

---

## WORKSHEET 0 – Learning Timeline

### Hoạt động 1 (08:15–08:40)

**2–3 kỹ năng nhóm tự tin nhất:**
1. RAG pipeline design – thiết kế luồng Retrieval-Augmented Generation từ document ingestion đến response
2. LLM prompting & context engineering – viết system prompt, few-shot, chain-of-thought cho banking domain
3. Product thinking & problem framing – xác định bài toán thực sự, đo lường ROI, thiết kế user journey

**Mô tả ngắn sản phẩm/agent đã làm:**
> Bank Operations Copilot (BOC) – AI assistant hỗ trợ nhân viên ngân hàng tra cứu quy định nội bộ, KYC checklist, SOP tín dụng và các bước xử lý hồ sơ. Người dùng nhập câu hỏi tự nhiên, hệ thống tìm kiếm trong knowledge base nội bộ (500+ tài liệu), trả lời kèm nguồn và mức độ tin cậy.

**Chủ đề chốt xuyên suốt cả ngày:** Bank Operations Copilot – từ phân tích deployment đến cost optimization

---

### Câu hỏi nhóm phải trả lời (Worksheet 0)

**❓ Sản phẩm này giải quyết bài toán gì?**

Nhân viên ngân hàng hiện mất 15–30 phút/ngày để tra cứu quy định từ hơn 500 tài liệu nội bộ phân tán. Sai sót trong tra cứu KYC và SOP dẫn đến rủi ro compliance, phạt từ cơ quan quản lý, và chậm trễ phục vụ khách hàng.

BOC giải quyết bằng cách:
- Tập trung hóa toàn bộ knowledge base vào một hệ thống
- Cho phép tra cứu tự nhiên bằng tiếng Việt/Anh trong < 3 giây
- Trích dẫn nguồn + cảnh báo khi độ tin cậy thấp → buộc human review

**Kết quả kỳ vọng:** giảm 70% thời gian tra cứu, tiết kiệm ~2 FTE/năm (~$36,000), giảm tỷ lệ lỗi KYC xuống < 1%.

---

**❓ Ai là người dùng chính?**

| Nhóm | Số lượng | Use case chính |
|---|---|---|
| Giao dịch viên (front-line) | ~800 người | Tra cứu quy trình KYC, giới hạn giao dịch, phí |
| Back-office | ~300 người | Kiểm tra SOP xử lý hồ sơ, biểu mẫu tín dụng |
| Compliance officer | ~50 người | Tra cứu quy định NHNN/SBV, audit checklist |

Người dùng phụ: IT admin (vận hành), quản lý chi nhánh (báo cáo).

---

**❓ Vì sao chủ đề này phù hợp để phân tích deployment và cost?**

1. **Dữ liệu nhạy cảm cao** → buộc phải cân nhắc on-prem vs cloud, không thể đơn giản deploy lên public cloud
2. **Quy định NHNN/SBV** về data sovereignty → ràng buộc pháp lý ảnh hưởng trực tiếp đến kiến trúc
3. **Volume thực tế đáng kể** (~2,000 req/ngày, peak 6,000) → cost optimization không phải lý thuyết mà là thực tế
4. **Tích hợp core banking cũ** (T24/Flexcube) → bài toán enterprise điển hình, không đơn giản là "gọi API"
5. **Human-in-the-loop bắt buộc** → cost structure phức tạp, không chỉ là token cost

---

## WORKSHEET 1 – Enterprise Deployment Clinic

### Hoạt động 2 (08:40–09:25)

**Bước 1: Bối cảnh tổ chức/khách hàng**

Ngân hàng thương mại cổ phần tại Việt Nam:
- Quy mô: ~2,000 nhân viên, 50+ chi nhánh toàn quốc
- Hạ tầng hiện tại: core banking T24/Flexcube, CRM nội bộ, hệ thống LOS (Loan Origination System)
- Tuân thủ: NHNN, SBV, ISO 27001, PCI-DSS (với giao dịch thẻ)
- Môi trường IT: on-premises datacenter tại Hà Nội + TP.HCM, kết nối VPN giữa chi nhánh

---

**Bước 2: Dữ liệu hệ thống sẽ động đến**

| Loại dữ liệu | Ví dụ | Nguồn |
|---|---|---|
| Policy nội bộ | Quy định tín dụng, biểu phí, giới hạn giao dịch | SharePoint/Drive nội bộ |
| KYC documents | Checklist xác minh khách hàng, mẫu CDD/EDD | Hệ thống AML |
| SOP tín dụng | Quy trình thẩm định, phê duyệt khoản vay | Document management system |
| Compliance docs | Công văn NHNN, quy định Basel III/IV | Regulatory portal |
| Hồ sơ khách hàng | Lịch sử giao dịch (dùng để trả lời câu hỏi cụ thể) | Core banking T24 |

---

**Bước 3: Mức độ nhạy cảm dữ liệu**

🔴 **RẤT CAO** – phân loại:
- **Confidential:** SOP nội bộ, policy chưa công bố, chiến lược kinh doanh
- **PII (Personally Identifiable Information):** thông tin khách hàng trong hồ sơ (tên, CMND/CCCD, số tài khoản, địa chỉ)
- **Regulated data:** dữ liệu thuộc phạm vi NHNN Circular 09/2023 về an toàn thông tin
- **Business sensitive:** thông tin định giá, margin, chiến lược cạnh tranh

→ **Kết luận:** Không được phép đưa bất kỳ dữ liệu nào lên public cloud nước ngoài mà không được NHNN/SBV chấp thuận.

---

**Bước 4: 3 ràng buộc enterprise lớn nhất**

**① Dữ liệu không được rời khỏi perimeter ngân hàng**
- PII khách hàng, dữ liệu tài chính, hồ sơ tín dụng tuyệt đối không đưa lên server nước ngoài
- Yêu cầu: LLM inference phải chạy on-premises hoặc trên cloud provider đặt tại Việt Nam (VNG Cloud, VNPT Cloud)
- Giải pháp kỹ thuật: PII masking layer trước khi dữ liệu vào bất kỳ prompt nào; LLM deployed on-prem

**② Audit trail bắt buộc, không thể bỏ**
- Mọi query, response, model version, user ID, timestamp phải được lưu trữ ≥ 5 năm
- Yêu cầu: immutable audit log, không thể xóa/sửa sau khi ghi
- Giải pháp kỹ thuật: ELK Stack (Elasticsearch + Logstash + Kibana) với WORM storage; hoặc Splunk Enterprise

**③ Tích hợp hệ thống cũ (Legacy integration)**
- Core banking T24, CRM, LOS dùng API cũ (SOAP/XML, batch file, không chuẩn REST)
- Yêu cầu: không được thay thế/migrate core banking, phải adapter
- Giải pháp kỹ thuật: API Gateway (Kong) + middleware adapter + Kafka event streaming; graceful degradation khi legacy down

---

**Bước 5 + 6: Chọn mô hình triển khai và lý do**

**→ Chọn: HYBRID**

| So sánh | Cloud (Public) | On-Premises | **Hybrid ✅** |
|---|---|---|---|
| Data sovereignty | ❌ Vi phạm NHNN | ✅ Đảm bảo | ✅ Đảm bảo |
| Chi phí khởi đầu | ✅ Thấp | ❌ CapEx lớn | ✅ Trung bình |
| Thời gian triển khai | ✅ Nhanh | ❌ 3–4 tháng | ⚠ 6–8 tuần |
| Khả năng scale | ✅ Dễ | ❌ Khó | ✅ Hybrid scaling |
| Audit & compliance | ⚠ Phụ thuộc vendor | ✅ Kiểm soát hoàn toàn | ✅ Kiểm soát |

**Lý do 1 – Tuân thủ pháp lý:**
LLM inference và toàn bộ dữ liệu PII nằm on-prem → 100% tuân thủ Thông tư NHNN về bảo mật dữ liệu khách hàng. Chỉ đưa metadata phi-PII và telemetry lên cloud để monitoring.

**Lý do 2 – Tối ưu chi phí không đánh đổi bảo mật:**
On-prem cho inference (cost amortized theo thời gian) + cloud cho monitoring/backup/CI-CD (pay-as-you-go). Tổng TCO thấp hơn full cloud (không phải trả token cost cho millions của requests) và thấp hơn full on-prem (không cần datacenter riêng cho toàn bộ stack).

---

### Gợi ý thảo luận – Câu trả lời

**Có cần audit trail không?**
→ **Bắt buộc.** Theo quy định nội bộ ngân hàng và NHNN, mọi hoạt động tư vấn/tra cứu có thể ảnh hưởng đến quyết định tài chính đều phải có audit trail. Đặc biệt với AI: nếu NV đưa ra quyết định dựa trên câu trả lời của AI mà sai → cần log để điều tra.

**Dữ liệu có được rời khỏi tổ chức không?**
→ **Không.** Dữ liệu PII và regulated data không được rời khỏi perimeter ngân hàng. Chỉ metadata tổng hợp (không chứa PII) mới được đưa lên cloud cho mục đích monitoring và analytics.

**Có cần tích hợp hệ thống cũ không?**
→ **Có, và đây là thách thức lớn nhất.** Core banking T24/Flexcube chạy SOAP/XML, không có REST API. Cần middleware adapter để BOC có thể truy vấn dữ liệu real-time khi cần. Phase 1 có thể dùng batch sync, Phase 2 cần real-time streaming qua Kafka.

**Nếu trả lời sai thì ai bị ảnh hưởng đầu tiên?**
→ **Compliance officer** bị ảnh hưởng đầu tiên (chịu trách nhiệm pháp lý). Tiếp theo là khách hàng (nếu quy trình KYC sai → từ chối giao dịch hợp lệ hoặc chấp thuận giao dịch không hợp lệ). Cuối cùng là ngân hàng (rủi ro phạt từ NHNN, tổn thất danh tiếng).

---

## WORKSHEET 2 – Cost Anatomy Lab

### Hoạt động 3 (09:35–10:15)

**Bước 1: Ước lượng traffic**

| Chỉ số | Ước tính | Giả định |
|---|---|---|
| Người dùng/ngày | ~500 NV | 25% trong 2,000 NV dùng hàng ngày |
| Request/ngày (avg) | ~2,000 req | 4 req/user/ngày |
| Peak traffic | ~6,000 req/ngày | 3× avg, vào 8–10h và 13–15h |
| Request/phút peak | ~70 req/min | Dồn trong 90 phút peak |
| Avg session length | ~5 phút | 3–5 câu hỏi/session |

---

**Bước 2: Ước lượng token (nếu dùng LLM API)**

| Thành phần | Tokens/request | Tổng/ngày (2,000 req) |
|---|---|---|
| System prompt | ~200 tokens | 400,000 |
| Retrieved context (RAG chunks) | ~400 tokens | 800,000 |
| User question | ~50 tokens | 100,000 |
| **Total input** | **~650 tokens** | **1,300,000/ngày** |
| Output (answer) | ~350 tokens | 700,000/ngày |
| **Total tokens/ngày** | **~1,000 tokens/req** | **~2,000,000/ngày** |

→ Với GPT-4o ($5/1M input, $15/1M output): **~$17/ngày = ~$510/tháng** chỉ riêng token cost
→ **Lý do chọn on-prem model:** tránh token cost này, amortize qua CapEx GPU server

---

**Bước 3: Các lớp cost (Cost Anatomy)**

| Lớp | Mô tả | Ước tính MVP | % tổng |
|---|---|---|---|
| **Compute (GPU)** | On-prem GPU server amortized (3 năm) | ~$400/tháng | 48% |
| **Token/API** | Nếu dùng cloud API fallback (dự phòng) | ~$180/tháng | 22% |
| **Human Review** | 0.5 FTE partial – review high-stakes queries | ~$100/tháng | 12% |
| **Storage/Vector DB** | MinIO object store + Qdrant vector DB | ~$80/tháng | 10% |
| **Logging/Audit** | ELK Stack licensing + storage | ~$30/tháng | 4% |
| **Maintenance/Ops** | DevOps overhead (patching, monitoring) | ~$40/tháng | 5% |
| **Tổng OpEx MVP** | | **~$830/tháng** | 100% |

---

**Bước 4: Cost MVP tổng thể**

**CapEx (một lần):**

| Hạng mục | Chi phí |
|---|---|
| Infrastructure – on-prem GPU server (NVIDIA A100 hoặc tương đương) | $15,000 |
| LLM fine-tuning – Mistral-7B với LoRA adapter trên banking domain | $4,500 |
| Vector DB + RAG pipeline setup (Qdrant + LangChain) | $3,000 |
| Document ingestion & indexing (500+ tài liệu) | $2,000 |
| API Gateway + Auth service (Kong + Keycloak) | $2,500 |
| Development & Integration (backend, frontend chat UI) | $20,000 |
| Security audit & penetration testing | $5,500 |
| **Tổng CapEx MVP** | **~$52,500** |

**OpEx hàng tháng:** ~$830/tháng

---

**Bước 5: Khi scale 5× và 10×**

| Lớp cost | Scale 5× | Scale 10× | Lý do |
|---|---|---|---|
| Compute (GPU) | +3–4× | +6–8× | Cần thêm node, không scale linear |
| Token (nếu dùng API) | +5× | +10× | Tuyến tính với request |
| Storage/Vector DB | +2× | +4× | Thêm collections, index |
| Logging/Audit | +3× | +5× | Log volume tăng mạnh |
| Human Review | +1.5× | +2× | Automation tăng dần, giảm tỷ lệ manual |
| Maintenance/Ops | +1.5× | +2× | Thêm người nhưng không linear |

**→ Phần tăng mạnh nhất khi scale:** Compute GPU (cần mua thêm hardware) và Token cost (nếu vẫn dùng cloud API) – đây là lý do tại sao semantic caching và smaller model là ưu tiên hàng đầu để optimization.

---

### Câu hỏi phải trả lời (Worksheet 2)

**❓ Cost driver lớn nhất của hệ thống là gì?**
→ **Compute GPU on-prem (~48% tổng OpEx).** Đây là chi phí cố định hàng tháng (amortized CapEx) không phụ thuộc volume. Khi scale, đây cũng là điểm đau lớn nhất vì cần mua thêm hardware. Nếu dùng cloud API thay vì on-prem, token cost sẽ vượt compute và trở thành driver lớn nhất.

**❓ Hidden cost nào dễ bị quên nhất?**
→ **Human Review cost.** Đây là chi phí thường bị bỏ qua trong các ước tính AI system:
- 0.5 FTE compliance expert review high-stakes queries
- Chi phí đào tạo NV dùng hệ thống (change management)
- Chi phí cập nhật knowledge base khi policy thay đổi (re-indexing, validation)
- Chi phí phát sinh khi model hallucinate → investigation, correction

**❓ Đội có chỗ nào đang ước lượng quá lạc quan không?**
→ **Có 2 điểm rủi ro:**
1. **Token count thực tế 2–3× estimate:** thực tế retrieval thường fetch nhiều hơn, prompt engineering adds overhead, conversation history accumulates
2. **Human Review tăng nhanh hơn dự kiến:** giai đoạn đầu, NV chưa trust AI → review rate cao hơn 50% tổng queries, không phải chỉ high-stakes queries

---

## WORKSHEET 3 – Cost Optimization Debate

### Hoạt động 4 (10:15–10:50)

**3 chiến lược được chọn:**

---

### Chiến lược ① – Smaller / Self-hosted Model

**Tiết kiệm phần nào:** Compute cost giảm 4–5×; loại bỏ hoàn toàn token API cost

**Mô tả:**
Fine-tune Mistral-7B-Instruct với LoRA (Low-Rank Adaptation) trên 500+ tài liệu banking nội bộ. Model nhỏ hơn 10× so với GPT-4 nhưng performance trên domain banking cụ thể có thể tương đương hoặc vượt trội nhờ fine-tuning chuyên biệt.

**Lợi ích:**
- Giảm inference cost 4–5× (chạy trên 1 GPU thay vì cluster lớn)
- Latency cải thiện 2× (model nhỏ inference nhanh hơn)
- Dữ liệu không bao giờ rời khỏi on-prem
- Không phụ thuộc vendor (OpenAI, Anthropic) về uptime và pricing

**Trade-off:**
- Cần 2–3 tuần fine-tuning + validation
- Cần ML Engineer chuyên biệt
- Accuracy trên out-of-domain queries có thể thấp hơn
- Cần re-fine-tune khi domain knowledge thay đổi lớn

**Thời điểm áp dụng:** **Làm ngay** từ Phase 1 – đây là nền tảng cho toàn bộ strategy

---

### Chiến lược ② – Semantic Caching

**Tiết kiệm phần nào:** 50% runtime cost; P95 latency giảm từ 3s xuống < 200ms cho cached queries

**Mô tả:**
Sử dụng Redis với semantic similarity search: khi nhận query mới, tính cosine similarity với embedding của các queries đã cached. Nếu similarity > 0.92 → trả về cached response, không cần chạy LLM. TTL: 24 giờ, tự động invalidate khi tài liệu nguồn được cập nhật.

**Lợi ích:**
- 65–70% queries là câu hỏi lặp lại (quy định phổ biến, FAQ của NV mới)
- Response time gần như instant cho cached queries
- Giảm GPU utilization → extend hardware lifetime
- Đơn giản để implement (Redis + sentence-transformers)

**Trade-off:**
- Cache invalidation phức tạp khi policy update → cần trigger tự động từ document management system
- Risk: stale response nếu cache không được invalidate đúng lúc
- Cần threshold tuning: quá cao → ít cache hit; quá thấp → trả lời sai

**Thời điểm áp dụng:** **Làm ngay** song song với Chiến lược ① – impact nhanh nhất trong 3 chiến lược

---

### Chiến lược ③ – Model Routing / Tiered Inference

**Tiết kiệm phần nào:** 40% API cost; cải thiện throughput tổng thể 2×

**Mô tả:**
Xây dựng classifier nhỏ phân loại mỗi query vào 1 trong 3 tier:
- **Tier 1 – Simple** (FAQ, lookup): → small fast model (Phi-3-mini hoặc rule-based) → latency < 500ms, cost ~10%
- **Tier 2 – Medium** (reasoning, multi-doc): → Mistral-7B fine-tuned → latency 1–3s, cost ~60%
- **Tier 3 – Complex** (legal interpretation, multi-hop): → full model hoặc human → latency 3–10s, cost ~30%

Dự kiến phân bổ: Tier 1 chiếm 50%, Tier 2 chiếm 35%, Tier 3 chiếm 15%.

**Lợi ích:**
- Giảm 40% tổng inference cost
- Throughput tăng vì Tier 1 giải phóng GPU cho Tier 2/3
- User experience tốt hơn: câu đơn giản trả lời nhanh

**Trade-off:**
- Cần classifier training + ongoing accuracy monitoring
- Complexity hệ thống tăng đáng kể
- Risk misclassification: câu phức tạp bị route sang Tier 1 → sai hoặc incomplete answer
- Cần A/B test kỹ trước khi go-live

**Thời điểm áp dụng:** **Để sau** – Phase 2, khi đã có đủ data về query patterns (ít nhất 3 tháng production data)

---

### Tổng kết – Chiến lược nào làm ngay, chiến lược nào để sau

| Chiến lược | Timing | Tiết kiệm | Effort |
|---|---|---|---|
| ① Smaller model (Mistral-7B LoRA) | **Làm ngay** | −60% compute | Cao (2–3 tuần) |
| ② Semantic caching (Redis) | **Làm ngay** | −50% runtime | Thấp (1 tuần) |
| ③ Model routing / Tiered inference | **Phase 2** | −40% cost | Rất cao |

**Lý do thứ tự ưu tiên:** Chiến lược ② có impact nhanh nhất và effort thấp nhất → làm trước. Chiến lược ① cần nhiều effort hơn nhưng là nền tảng dài hạn → bắt đầu song song. Chiến lược ③ cần production data để train classifier → không thể làm trước khi system go-live.

---

## WORKSHEET 4 – Scaling & Reliability Tabletop

### Hoạt động 5 (10:50–11:25)

---

### Tình huống 1: Traffic tăng đột biến

**Tác động tới user:**
- Latency tăng từ 3s lên 10–30s
- Timeout errors (HTTP 504) tăng cao
- NV bỏ cuộc, quay về tra cứu thủ công → mất tin tưởng vào hệ thống
- Compliance risk: NV đưa ra quyết định dựa trên thông tin không hoàn chỉnh

**Phản ứng ngắn hạn:**
- Rate limit per user: 20 req/min (giảm từ unlimited)
- Queue incoming requests với estimated wait time hiển thị cho user
- Tắt tạm thời các feature tốn compute nhất (multi-doc comparison, report generation)
- Hiển thị message "Hệ thống đang tải cao – vui lòng chờ X giây"

**Giải pháp dài hạn:**
- Horizontal scaling: thêm inference node khi GPU utilization > 80% trong 5 phút liên tục
- Load balancer (HAProxy/Nginx) phân tải trước cụm LLM nodes
- Auto-scaling trigger dựa trên queue depth (threshold: > 100 requests pending)
- Read replica cho Vector DB khi concurrent similarity search tăng cao
- Async processing cho non-urgent queries (report, batch analysis)

**Metric cần monitor:**
- GPU utilization (per node)
- Request queue depth
- P50/P95/P99 latency
- Error rate (4xx, 5xx)
- Concurrent users

---

### Tình huống 2: Provider Timeout / LLM Error

**Tác động tới user:**
- Response rỗng hoặc error message không thân thiện
- NV không biết câu trả lời → có thể đưa ra quyết định sai về KYC, tín dụng
- Mất tin tưởng vào AI system, khó recover reputation

**Phản ứng ngắn hạn:**
- Retry policy: 3 lần với exponential backoff (1s, 2s, 4s)
- Fallback sang cached response nếu query đã có trong cache
- Hiển thị partial response nếu model bắt đầu trả lời trước khi timeout
- Alert on-call DevOps trong vòng 30 giây nếu error rate > 5%

**Giải pháp dài hạn:**
- Circuit breaker pattern (Hystrix hoặc Resilience4j): sau 5 lỗi liên tiếp → open circuit, không gửi thêm request lên LLM trong 60s
- Secondary LLM fallback: nếu primary model down → route sang secondary (smaller/faster) model
- SLA monitoring: alert khi response time P95 > 5s kéo dài > 2 phút
- Health check endpoint cho LLM service, tích hợp vào load balancer

**Metric cần monitor:**
- Error rate (4xx, 5xx per endpoint)
- LLM timeout count
- Circuit breaker state (closed/open/half-open)
- Recovery time sau incident

---

### Tình huống 3: Response chậm (P95 > 5 giây)

**Tác động tới user:**
- NV mất kiên nhẫn sau 3–5 giây không có phản hồi
- Perception: "AI này không tốt, chậm hơn Google Search"
- Adoption rate giảm → dự án thất bại dù accuracy tốt

**Phản ứng ngắn hạn:**
- Implement streaming response (hiển thị từng token ngay khi generate)
- Warm-up cache: chạy batch query top-100 câu hỏi phổ biến vào đầu ngày làm việc
- Tăng GPU batch size để tối ưu throughput
- Hiển thị typing indicator + estimated time để user biết system đang xử lý

**Giải pháp dài hạn:**
- Semantic cache cho top-500 queries phổ biến → target cache hit rate > 65%
- Prompt compression (LLMLingua): giảm 30% input tokens → giảm inference time tỷ lệ thuận
- KV cache optimization: tái sử dụng computed attention keys/values cho shared context (system prompt)
- Speculative decoding: chạy small draft model để predict tokens, large model verify → tăng tốc 2×

**Metric cần monitor:**
- P50/P95/P99 latency (end-to-end, per stage)
- Cache hit rate
- Time-to-first-token (TTFT)
- Tokens per second (throughput)
- RAG retrieval latency (riêng)

---

### Metric tổng hợp cần monitor

| Metric | Target | Alert threshold |
|---|---|---|
| Uptime | 99.9% | < 99.5% trong 1 giờ |
| P95 Latency | < 3s | > 5s kéo dài > 5 phút |
| Error rate | < 0.5% | > 2% trong 5 phút |
| GPU utilization | < 80% avg | > 90% trong 10 phút |
| Cache hit rate | > 60% | < 40% |
| Queue depth | < 50 requests | > 100 requests |
| RAG faithfulness score | > 0.85 | < 0.75 trong 1 giờ |

---

### Fallback Proposal (tổng thể)

```
Request vào
    ↓
[1] Semantic Cache hit? → Trả lời ngay (< 200ms)
    ↓ Miss
[2] LLM available & healthy? → Generate response (< 3s)
    ↓ LLM down/timeout
[3] Secondary model (smaller, faster)? → Degraded response + warning (< 5s)
    ↓ All models down
[4] Rule-based FAQ (top-50 câu hỏi phổ biến, hardcoded)? → Basic answer + "please verify"
    ↓ Query not in FAQ
[5] Human escalation queue → "Câu hỏi của bạn đã được gửi tới team Compliance, phản hồi trong 2 giờ"
```

**Request nào cần real-time vs async:**
- **Real-time:** tra cứu quy trình, Q&A, lookup thông tin
- **Async:** report generation, batch compliance scan, document comparison dài

**Queue và circuit breaker:**
- **Có** – queue cho async requests, circuit breaker cho LLM calls
- Circuit breaker: 5 lỗi trong 10s → open; thử lại sau 60s

---

## WORKSHEET 5 – Skills Map & Track Direction

### Hoạt động 6 (11:25–11:45)

**Tự chấm năng lực nhóm (1–5):**

| Mảng | Điểm | Điểm mạnh | Điểm yếu |
|---|---|---|---|
| Business / Product | 4/5 | Problem framing, ROI analysis, user research, stakeholder communication | Chưa có kinh nghiệm enterprise sales, chưa làm việc với compliance team thực tế |
| Infra / Data / Ops | 3/5 | Basic cloud (AWS/GCP), Docker, SQL | Chưa biết on-prem GPU setup, Kafka, MLOps, zero-trust security |
| AI Engineering / Application | 4/5 | LLM prompting, RAG pipeline, agent design, LangChain/LlamaIndex | Chưa fine-tune model lớn, chưa biết vLLM/TGI deployment, thiếu kinh nghiệm production |

**Điểm mạnh chung của nhóm:** Hiểu bài toán business + có thể build prototype AI nhanh
**Điểm yếu chung:** Production-grade infrastructure và compliance engineering

---

**Kỹ năng cần bù (2–3 kỹ năng):**

1. **DevSecOps / Zero-trust security** – hiểu mTLS, vault secrets management, network segmentation, penetration testing. Thiếu kỹ năng này không thể deploy production ở banking environment.

2. **MLOps (model lifecycle management)** – model versioning, A/B testing, shadow deployment, automated retraining pipeline. Thiếu kỹ năng này → production model decay không được phát hiện.

3. **Banking compliance framework** – hiểu Thông tư NHNN về an toàn thông tin, PCI-DSS, GDPR/PDPA basics, audit readiness. Thiếu kỹ năng này → product có thể bị dừng bởi regulator dù technically tốt.

---

**Chọn Track Phase 2:**

| Track | Mô tả | Độ phù hợp | Lý do |
|---|---|---|---|
| **Track A – RAG & Knowledge Management** | Nâng cấp RAG pipeline: multi-hop reasoning, knowledge graph, semantic chunking, auto-update | ⭐⭐⭐⭐⭐ | Phù hợp nhất với strength của nhóm (AI Engineering 4/5), impact trực tiếp nhất với sản phẩm |
| **Track C – Analytics & Insights** | Query pattern analysis, knowledge gap detection, compliance risk scoring | ⭐⭐⭐⭐ | Có thể chạy song song Track A, tận dụng Business/Product strength (4/5) |
| **Track B – Agentic Workflow** | Agent tự điền form, core banking integration, multi-agent | ⭐⭐⭐ | Phù hợp sau Track A, cần Infra/Ops strength cao hơn (hiện 3/5) |

**→ Khuyến nghị: Bắt đầu Track A, chạy song song Track C từ tháng 3, mở Track B sau khi Infra/Ops lên được 4/5**

---

## BUỔI CHIỀU – Sprint Plan

### 4.1. Checklist Zone (13:30–13:45)

- ☑ Zone của nhóm: **Zone 3 – Banking & Financial Services**
- ☑ Presenter: [Thành viên 1] – trình bày 7 khối nội dung
- ☑ Q&A lead: [Thành viên 2] – phụ trách technical questions
- ☑ Format: **Slide** (20 slides, bright light theme)
- ☑ Backup: poster tóm tắt 1 trang

---

### 4.2. Sprint 1 – 7 Khối Nội Dung (14:00–15:10)

**Khối 1 – Project Overview**
- Tên: Bank Operations Copilot (BOC v1.0)
- User: Giao dịch viên · Back-office · Compliance officer (~1,150 NV)
- Bài toán: Giảm 70% thời gian tra cứu quy định, tiết kiệm ~2 FTE/năm
- Scope MVP: RAG chatbot + 3 document collections + audit log + PII masking

**Khối 2 – Enterprise Context**
- Bối cảnh: Ngân hàng thương mại, 2,000 NV, 50+ chi nhánh, tuân thủ NHNN/SBV
- 3 ràng buộc: Data sovereignty + Audit trail bắt buộc + Legacy system integration
- Dữ liệu nhạy cảm: PII, regulated data, business confidential

**Khối 3 – Deployment Choice**
- Chọn: HYBRID (LLM on-prem + monitoring/backup cloud)
- Lý do: Tuân thủ pháp lý + tối ưu cost không đánh đổi bảo mật
- Kiến trúc: On-prem zone ↔ DMZ/API GW ↔ Cloud zone (non-PII only)

**Khối 4 – Cost Analysis**
- MVP CapEx: ~$52,500 (một lần)
- MVP OpEx: ~$830/tháng
- Growth (tháng 4–12): thêm ~$110,170
- ROI: 2 FTE saved × $18K/năm = $36K/năm → break-even 17 tháng

**Khối 5 – Optimization Plan**
- ① Smaller model (Mistral-7B LoRA): làm ngay, −60% compute
- ② Semantic caching (Redis): làm ngay, −50% runtime
- ③ Model routing: Phase 2, −40% cost

**Khối 6 – Reliability Plan**
- SLA: 99.9% uptime, P95 < 3s, 200 req/min, RTO < 30 phút
- 3 tình huống: Traffic spike + LLM timeout + Slow response
- Fallback: Cache → Secondary model → Rule-based → Human escalation
- Human review bắt buộc: credit approval, KYC modification, confidence < 0.85

**Khối 7 – Track & Next Steps**
- Track A (RAG++) bắt đầu ngay
- Track C song song từ tháng 3
- Track B sau khi Track A stable
- Next steps: phê duyệt budget tuần này → POC 4 tuần compliance pilot → go-live

---

### 4.3. Sprint 2 – Cấu Trúc Slide (15:20–16:00)

| Slide # | Nội dung | Key message |
|---|---|---|
| 1 | Cover – Tên dự án, team | Bank Operations Copilot |
| 2 | Agenda – 7 khối nội dung | Cấu trúc trình bày |
| 3 | Bài toán & Pain points | 4 pain points, 1 mục tiêu rõ ràng |
| 4 | Enterprise context & ràng buộc | 3 ràng buộc CRITICAL, HIGH, MEDIUM |
| 5 | So sánh Cloud/On-prem/Hybrid | Hybrid is the answer |
| 6 | Kiến trúc Hybrid chi tiết | 3 zones + mTLS |
| 7 | Cost anatomy (MVP) | $52,500 CapEx + $830/tháng |
| 8 | Cost growth | ROI 17 tháng break-even |
| 9 | 3 chiến lược optimization | Immediate + Future |
| 10 | Reliability tabletop | 3 scenarios + fallback |
| 11 | SLA targets | 4 KPIs cụ thể |
| 12 | Skills Map | Điểm mạnh/yếu + gap |
| 13 | Track Phase 2 | Track A → C → B |
| 14 | Decision points | 6 câu hỏi RESOLVED |
| 15 | Next steps timeline | 5 milestones 8 tuần |

---

## Tóm Tắt Tất Cả Câu Hỏi & Câu Trả Lời

### Các điểm tranh luận chính và kết luận

| Câu hỏi | Câu trả lời ngắn |
|---|---|
| Cloud, On-prem hay Hybrid? | **Hybrid** – LLM on-prem, monitoring/backup cloud |
| Phần nào được đưa vào prompt? | **Chỉ metadata + PII-masked chunks** – không có raw customer data |
| Ở đâu bắt buộc có human review? | **Credit approval, KYC modification, legal clauses, confidence < 0.85** |
| Cost driver lớn nhất? | **Compute GPU on-prem (48%** tổng OpEx) |
| Hidden cost dễ quên nhất? | **Human Review + Change management** |
| Chiến lược optimization nào làm ngay? | **Semantic caching + Smaller model (song song)** |
| Request nào cần real-time? | **Tra cứu Q&A** – async cho report/batch |
| Fallback strategy? | **Cache → Secondary model → Rule-based FAQ → Human queue** |
| Track Phase 2 nào phù hợp? | **Track A (RAG++)** trước, **Track C** song song |
| Làm sao chứng minh ROI? | **Pilot 4 tuần** – đo time-to-answer, accuracy, satisfaction → 2 FTE saved/năm |

---

*Bank Operations Copilot · Lab 15 · AICB-P1 · Enterprise Readiness Review*

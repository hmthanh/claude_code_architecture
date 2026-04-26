# Khám Phá Claude Code: Không Gian Thiết Kế của Các Hệ Thống AI Agent Hiện Tại và Tương Lai

GitHub: https://github.com/VILA-Lab/Dive-into-Claude-Code

---

## Tóm Tắt (Abstract)

Claude Code là một công cụ lập trình có tính agentic (tác nhân tự chủ) — có khả năng chạy các lệnh shell, chỉnh sửa tệp, và gọi các dịch vụ bên ngoài thay mặt cho người dùng. Nghiên cứu này mô tả kiến trúc toàn diện của hệ thống bằng cách phân tích mã nguồn TypeScript công khai (phiên bản v2.1.88), đồng thời so sánh với OpenClaw — một hệ thống AI agent mã nguồn mở độc lập giải quyết nhiều câu hỏi thiết kế tương tự nhưng trong một bối cảnh triển khai khác.

Phân tích của chúng tôi xác định **năm giá trị và triết lý con người** làm động lực cho kiến trúc này (quyền quyết định của con người, an toàn và bảo mật, thực thi đáng tin cậy, khuếch đại năng lực, và khả năng thích ứng theo ngữ cảnh), đồng thời truy xuất chúng qua **mười ba nguyên tắc thiết kế** đến các lựa chọn triển khai cụ thể. Cốt lõi của hệ thống là một vòng lặp `while` đơn giản: gọi mô hình → chạy công cụ → lặp lại. Tuy nhiên, phần lớn mã nguồn nằm ở các hệ thống xung quanh vòng lặp này: hệ thống phân quyền với bảy chế độ và một bộ phân loại dựa trên ML, pipeline nén ngữ cảnh năm tầng, bốn cơ chế mở rộng (MCP, plugins, skills, và hooks), cơ chế ủy quyền và điều phối subagent, cùng bộ lưu trữ phiên theo kiểu append-only.

So sánh với OpenClaw — một gateway trợ lý cá nhân đa kênh — cho thấy cùng một câu hỏi thiết kế có thể cho ra những kiến trúc khác nhau khi bối cảnh triển khai thay đổi: từ đánh giá an toàn từng hành động đến kiểm soát truy cập ở cấp perimeter, từ vòng lặp CLI đơn lẻ đến một runtime nhúng trong mặt phẳng điều khiển gateway, và từ mở rộng cửa sổ ngữ cảnh đến đăng ký khả năng toàn gateway. Cuối cùng, chúng tôi xác định **sáu hướng thiết kế mở** cho các hệ thống agent trong tương lai, dựa trên các tài liệu thực nghiệm, kiến trúc và chính sách gần đây.

> **Tuyên bố miễn trách nhiệm:** Tất cả tài liệu sử dụng trong công trình này đều được lấy từ các nguồn công khai trực tuyến. Chúng tôi không sử dụng bất kỳ tài liệu riêng tư, bảo mật hoặc trái phép nào, và không có ý định xâm phạm bản quyền hay quyền sở hữu trí tuệ. Quyền sở hữu trí tuệ gốc đối với mã nguồn thuộc về Anthropic.

---

## 1. Giới Thiệu (Introduction)

Việc phát triển phần mềm có sự hỗ trợ của AI đã tiến hóa từ các công cụ tự động hoàn thành mã như GitHub Copilot, qua các trợ lý tích hợp IDE như Cursor, đến các hệ thống agentic hoàn toàn tự chủ — có khả năng lập kế hoạch sửa đổi nhiều bước, thực thi lệnh shell, đọc/ghi tệp, và tự lặp lại trên kết quả đầu ra của chính mình. Claude Code là một công cụ lập trình agentic được Anthropic phát hành. Tài liệu chính thức mô tả một "vòng lặp agentic" — lập kế hoạch và thực thi các hành động hướng đến mục tiêu, có thể gọi công cụ, đánh giá kết quả, và tiếp tục cho đến khi hoàn thành nhiệm vụ. Sự chuyển dịch từ "gợi ý" sang "hành động tự chủ" đặt ra những yêu cầu kiến trúc không có đối tác tương đương trong các công cụ dựa trên completion. Những yêu cầu này định nghĩa một _không gian thiết kế_ — một tập hợp các câu hỏi lặp đi lặp lại liên quan đến an toàn, quản lý ngữ cảnh, khả năng mở rộng và ủy quyền mà mọi coding agent đều phải điều hướng. Nghiên cứu này sử dụng phân tích ở cấp mã nguồn của Claude Code để cho thấy một hệ thống sản xuất thực sự trả lời những câu hỏi đó như thế nào.

Dù mức độ ứng dụng ngày càng tăng, Anthropic chỉ công bố tài liệu hướng dẫn người dùng cho Claude Code mà không có mô tả kiến trúc chi tiết. Nghiên cứu này sử dụng phân tích mã nguồn để mô tả các quyết định thiết kế kiến trúc. Một khảo sát nội bộ của Anthropic với 132 kỹ sư và nhà nghiên cứu cho thấy khoảng 27% các tác vụ được hỗ trợ bởi Claude Code là những công việc mà người dùng sẽ không thử thực hiện nếu không có công cụ này — gợi ý rằng kiến trúc tạo ra những quy trình làm việc mới về mặt chất lượng, chứ không chỉ đơn thuần là tăng tốc các quy trình hiện có.

Trong công trình này, chúng tôi trước tiên xác định **năm giá trị/triết lý con người** và **mười ba nguyên tắc thiết kế** làm động lực cho kiến trúc (Phần 2), sau đó tổ chức phân tích thành ba phần:

**1. Phân tích không gian thiết kế.** Chúng tôi xác định các câu hỏi thiết kế lặp đi lặp lại (lý luận nằm ở đâu, vòng lặp lặp được cấu trúc ra sao, chính sách an toàn nào được áp dụng, bề mặt mở rộng được phân vùng thế nào, ngữ cảnh được quản lý ra sao, công việc được ủy quyền qua các subagent như thế nào, và phiên làm việc được lưu trữ ra sao) — rồi phân tích câu trả lời của Claude Code qua cấu trúc cấp cao 7 thành phần và kiến trúc hệ thống con 5 tầng, truy xuất từng lựa chọn đến các tệp nguồn cụ thể (Phần 3). Mục tiêu phân tích là xây dựng sự hiểu biết sâu sắc về cơ chế hệ thống, nhằm cung cấp thông tin cho việc thiết kế các hệ thống agent tốt hơn và mạnh mẽ hơn.

**2. Đối chiếu kiến trúc với OpenClaw.** Ngoài việc phân tích bản thân Claude Code, chúng tôi còn so sánh triết lý thiết kế của nó với hệ thống agent mã nguồn mở OpenClaw — một gateway trợ lý cá nhân đa kênh — trên sáu chiều thiết kế, để cho thấy cùng một câu hỏi lặp đi lặp lại sẽ cho ra những câu trả lời khác nhau trong các bối cảnh triển khai khác nhau (Phần 10). Sự so sánh này giúp làm rõ cách bối cảnh triển khai, mục tiêu sản phẩm, yêu cầu an toàn, và giả định về người dùng định hình các lựa chọn kiến trúc theo những cách khác nhau.

**3. Các hướng mở cho hệ thống agent tương lai.** Dựa trên phân tích không gian thiết kế và sự đối chiếu với OpenClaw, Phần 12 xác định sáu hướng mở bao gồm: khoảng cách giữa khả năng quan sát và đánh giá, lưu trữ xuyên phiên, sự tiến hóa của ranh giới harness, mở rộng theo chiều sâu, quản trị, và góc nhìn đánh giá — mỗi hướng đều dựa trên tài liệu thực nghiệm, kiến trúc và chính sách.

Vòng lặp agent cốt lõi là một chu kỳ `while-true` có quản lý trạng thái. Các hệ thống con xung quanh — cho an toàn, khả năng mở rộng, quản lý ngữ cảnh, ủy quyền và lưu trữ — chiếm phần lớn trong quá trình triển khai. Phân tích ở cấp mã nguồn cho phép chúng tôi xác định các lựa chọn thiết kế, ranh giới hệ thống con, và các đánh đổi triển khai trực tiếp từ bản thân hệ thống, thay vì chỉ suy luận từ mô tả sản phẩm.

**Ví dụ xuyên suốt.** Để giữ cho kiến trúc cụ thể, chúng tôi theo dõi tác vụ _"Sửa test thất bại trong `auth.test.ts`"_ xuyên suốt từ Phần 3 đến Phần 9. Ví dụ này minh họa cách một yêu cầu người dùng tưởng chừng đơn giản kích hoạt nhiều tầng kiến trúc — bao gồm gọi công cụ, kiểm tra phân quyền, chọn lọc ngữ cảnh, sửa lỗi lặp, ủy quyền và lưu trữ phiên.

**Cấu trúc bài báo.** Phần 2 xác định các giá trị con người và nguyên tắc thiết kế làm động lực cho kiến trúc. Phần 3 giới thiệu kiến trúc cấp cao và các câu hỏi thiết kế nó trả lời. Các Phần 4–9 phân tích các lựa chọn thiết kế của từng hệ thống con lớn. Phần 10 đối chiếu phân tích với OpenClaw. Phần 11 thảo luận, và Phần 12 khảo sát các câu hỏi mở cho các hệ thống agent tương lai. Các Phần 13 và 14 trình bày công trình liên quan và kết luận. Phụ lục mô tả cơ sở bằng chứng và phương pháp luận.

---

## 2. Triết Lý Thiết Kế, Nguyên Tắc Thiết Kế và Động Lực Kiến Trúc

Các coding agent trong môi trường sản xuất được xây dựng bởi con người, phục vụ con người — và các quyết định kiến trúc mà chúng thể hiện phản ánh niềm tin của những người tạo ra chúng về điều gì thực sự quan trọng. Phần này xác định các giá trị con người làm động lực cho thiết kế của Claude Code, truy xuất chúng qua các nguyên tắc thiết kế lặp đi lặp lại, và đặt ra các câu hỏi trong không gian thiết kế để tổ chức phần còn lại của phân tích.

Khung làm việc của Anthropic về các agent an toàn nêu ra một căng thẳng trung tâm: _"Các agent phải có khả năng hoạt động tự chủ; chính sự vận hành độc lập đó mới tạo ra giá trị cho chúng. Nhưng con người phải giữ quyền kiểm soát cách mục tiêu của họ được theo đuổi."_ Claude's Constitution giải quyết điều này không phải qua các thủ tục quyết định cứng nhắc, mà bằng cách nuôi dưỡng _"phán đoán tốt và các giá trị đúng đắn có thể được áp dụng theo từng ngữ cảnh."_ Những cam kết này, cùng với các phát hiện thực nghiệm về cách các nhà phát triển thực sự sử dụng công cụ, chỉ ra năm giá trị con người định hình kiến trúc.

---

### 2.1 Năm Giá Trị và Triết Lý

**Quyền Quyết Định của Con Người (Human Decision Authority)**

Con người giữ quyền quyết định tối thượng về những gì hệ thống làm, được tổ chức thông qua một hệ thống phân cấp principal (Anthropic → operators → users) nhằm hình thức hóa ai có thẩm quyền đối với điều gì. Hệ thống được thiết kế để con người có thể thực thi quyền kiểm soát có hiểu biết: quan sát hành động theo thời gian thực, phê duyệt hoặc từ chối các thao tác được đề xuất, ngắt các thao tác đang thực hiện, và kiểm tra lại sau khi hoàn tất.

Khi Anthropic phát hiện rằng người dùng phê duyệt 93% các lời nhắc phân quyền, phản ứng không phải là thêm nhiều cảnh báo hơn, mà là tái cấu trúc vấn đề: xác định các ranh giới rõ ràng (sandboxing, bộ phân loại auto-mode) trong đó agent có thể hoạt động tự do — thay vì phê duyệt từng hành động mà người dùng sẽ dừng xem xét khi đã quen với nó.

---

**An Toàn, Bảo Mật và Quyền Riêng Tư (Safety, Security, and Privacy)**

Hệ thống bảo vệ con người, mã nguồn, dữ liệu và cơ sở hạ tầng của họ khỏi bị tổn hại — ngay cả khi con người không chú ý hoặc mắc lỗi. Giá trị này khác biệt so với Quyền Quyết Định của Con Người: quyền quyết định nói về _quyền lựa chọn_ của con người, còn an toàn nói về _nghĩa vụ bảo vệ của hệ thống ngay cả khi quyền đó không được thực thi_.

Khung an toàn agent của Anthropic xác định riêng biệt việc bảo mật tương tác agent và bảo vệ quyền riêng tư qua các tương tác kéo dài là các cam kết cốt lõi. Mô hình mối đe dọa trong auto-mode nhắm đến bốn danh mục rủi ro: hành vi quá hăng hái, lỗi vô ý, tấn công prompt injection, và sự lệch lạc của mô hình.

---

**Thực Thi Đáng Tin Cậy (Reliable Execution)**

Agent thực hiện đúng những gì con người thực sự muốn, duy trì sự nhất quán theo thời gian, và hỗ trợ xác minh kết quả trước khi tuyên bố hoàn thành. Giá trị này bao gồm cả tính đúng đắn trong một lượt (liệu nó có diễn giải yêu cầu trung thực không?) lẫn độ tin cậy theo chiều dài (liệu nó có duy trì nhất quán qua ranh giới cửa sổ ngữ cảnh, tiếp tục phiên, và ủy quyền đa agent không?).

Tài liệu sản phẩm của Anthropic mô tả một vòng lặp ba giai đoạn mà agent lặp đi lặp lại cho đến khi hoàn thành nhiệm vụ: **thu thập ngữ cảnh → thực hiện hành động → xác minh kết quả**. Hướng dẫn thiết kế agent nhấn mạnh rằng _"sự thật từ môi trường"_ ở mỗi bước mới đánh giá được tiến độ. Hướng dẫn thiết kế harness cũng lưu ý rằng _"các agent có xu hướng tự tin ca ngợi công việc của mình"_ ngay cả khi chất lượng ở mức trung bình — điều này là động lực để tách biệt việc tạo ra khỏi việc đánh giá.

---

**Khuếch Đại Năng Lực (Capability Amplification)**

Agent giúp con người làm được những gì họ không thể hoặc không muốn làm một mình — không chỉ nhanh hơn mà còn mở ra các loại tác vụ hoàn toàn mới. Khảo sát nội bộ của Anthropic với 132 kỹ sư và nhà nghiên cứu phát hiện rằng 27% các tác vụ được hỗ trợ bởi Claude Code là những công việc _sẽ không được thử thực hiện_ nếu không có công cụ này. Đây không chỉ là tăng tốc — đây là mở rộng ranh giới của những gì được coi là khả thi.

Khuếch đại năng lực yêu cầu agent có thể truy cập vào các công cụ thực sự (shell, filesystem, web, dịch vụ bên ngoài), có thể ủy quyền công việc phức tạp cho các subagent, và có thể tích hợp với các hệ thống bên ngoài thông qua các cơ chế mở rộng tiêu chuẩn.

---

**Khả Năng Thích Ứng Theo Ngữ Cảnh (Contextual Adaptability)**

Agent thích nghi với các môi trường triển khai, sở thích người dùng, và yêu cầu tổ chức — không hoạt động theo một cấu hình cứng nhắc duy nhất. Điều này biểu hiện trong cả cấu hình tĩnh (CLAUDE.md, biến môi trường, flags tính năng) lẫn thích ứng động (lựa chọn công cụ theo ngữ cảnh, cô đọng ngữ cảnh khi cần).

Sự thích ứng này không phải là tùy tiện — nó hoạt động trong các ràng buộc được thiết lập bởi hệ thống phân cấp principal và không được vi phạm các cam kết về an toàn.

---

### 2.2 Mười Ba Nguyên Tắc Thiết Kế

Năm giá trị trên được cụ thể hóa thành mười ba nguyên tắc thiết kế xuyên suốt kiến trúc. Bảng dưới đây cho thấy mỗi nguyên tắc bắt nguồn từ giá trị nào và biểu hiện ở đâu trong hệ thống:

| Nguyên tắc                                | Giá trị gốc           | Biểu hiện trong kiến trúc              |
| ----------------------------------------- | --------------------- | -------------------------------------- |
| 1. Phân cấp principal rõ ràng             | Quyền quyết định      | Hệ thống phân quyền 7 chế độ           |
| 2. Ranh giới an toàn tối thiểu            | An toàn               | Bộ phân loại ML trong auto-mode        |
| 3. Xác minh trước khi cam kết             | Thực thi đáng tin cậy | Vòng lặp ba giai đoạn                  |
| 4. Tách biệt tạo ra và đánh giá           | Thực thi đáng tin cậy | Harness riêng cho evaluation           |
| 5. Ngữ cảnh là tài nguyên                 | Khuếch đại năng lực   | Pipeline nén 5 tầng                    |
| 6. Công cụ là ranh giới năng lực          | Khuếch đại năng lực   | 42+ tool subdirectories                |
| 7. Ủy quyền có cấu trúc                   | Khuếch đại năng lực   | Subagent dispatch qua AgentTool        |
| 8. Mở rộng theo chuẩn mở                  | Thích ứng ngữ cảnh    | MCP, plugins, skills, hooks            |
| 9. Cấu hình phân tầng                     | Thích ứng ngữ cảnh    | CLAUDE.md, env vars, feature flags     |
| 10. Lưu trữ append-only                   | Thực thi đáng tin cậy | Session storage với audit trail        |
| 11. Giảm thiểu bề mặt tấn công            | An toàn & Bảo mật     | Phân quyền tối thiểu theo mặc định     |
| 12. Quan sát được theo thời gian thực     | Quyền quyết định      | Streaming output, interrupt support    |
| 13. Kinh tế token như ràng buộc cắt ngang | Tất cả giá trị        | Cân bằng chi phí-lợi ích toàn hệ thống |

Nguyên tắc thứ 13 — **kinh tế token** — đặc biệt quan trọng vì nó không phục vụ một giá trị duy nhất mà là ràng buộc đồng thời tất cả năm giá trị: ngữ cảnh bị giới hạn có nghĩa là mọi byte được đưa vào cửa sổ ngữ cảnh đều là một đánh đổi giữa an toàn, năng lực, độ tin cậy và khả năng thích ứng.

---

## 3. Kiến Trúc Cấp Cao

Phần này giới thiệu cấu trúc tổng thể của Claude Code — bảy thành phần cấp cao và cách chúng phối hợp với nhau để trả lời các câu hỏi thiết kế cốt lõi.

---

### 3.1 Bảy Thành Phần Cấp Cao

Kiến trúc của Claude Code có thể được chia thành bảy thành phần chính:

| Thành phần                         | Tệp chính                      | Vai trò                                              |
| ---------------------------------- | ------------------------------ | ---------------------------------------------------- |
| **1. Entry Point & Mode Dispatch** | `main.tsx` (804KB)             | Khởi động hệ thống, phân loại chế độ hoạt động       |
| **2. Agent Loop**                  | `query.ts` (68KB)              | Vòng lặp cốt lõi: gọi model → chạy tool → lặp lại    |
| **3. Tool System**                 | `tools/` (~42 subdirs)         | Triển khai ~42 công cụ với schema, mô tả, phân quyền |
| **4. Permission System**           | `utils/permissions/`           | 7 chế độ phân quyền + bộ phân loại ML                |
| **5. Context Management**          | `compact.ts`, `query/`         | Pipeline nén ngữ cảnh 5 tầng                         |
| **6. Subagent & Delegation**       | `AgentTool.tsx`, `runAgent.ts` | Ủy quyền và điều phối subagent                       |
| **7. Session Storage**             | `history.ts`                   | Lưu trữ phiên theo kiểu append-only                  |

---

### 3.2 Vòng Lặp Cốt Lõi

Trái tim của toàn bộ hệ thống là một vòng lặp đơn giản đến bất ngờ:

```
while (true) {
    1. Gọi model với ngữ cảnh hiện tại
    2. Nhận phản hồi (text hoặc tool call)
    3. Nếu là tool call → thực thi tool → thêm kết quả vào ngữ cảnh
    4. Nếu là text cuối cùng → dừng lại
    5. Kiểm tra giới hạn ngữ cảnh → nén nếu cần
}
```

Sự đơn giản này là cố ý. Phần lớn độ phức tạp của hệ thống **không nằm trong vòng lặp** mà nằm ở các hệ thống xung quanh nó — kiểm soát những gì đi vào vòng lặp, những gì được phép thực thi, và những gì được lưu trữ lại.

---

### 3.3 Các Câu Hỏi Thiết Kế Cốt Lõi và Câu Trả Lời của Claude Code

Mọi hệ thống coding agent đều phải đối mặt với bảy câu hỏi thiết kế lặp đi lặp lại. Dưới đây là cách Claude Code trả lời từng câu hỏi:

---

**Câu hỏi 1: Lý luận nằm ở đâu?**
_Mô hình hay harness là nơi ra quyết định chính?_

Claude Code đặt **toàn bộ lý luận trong mô hình**. Harness (tức là mã TypeScript xung quanh) không cố gắng lập kế hoạch hay ra quyết định — nó chỉ thực thi những gì mô hình yêu cầu, kiểm tra phân quyền, và trả kết quả về. Đây là lựa chọn thiết kế có chủ ý: mô hình ngôn ngữ lớn giỏi lý luận hơn bất kỳ hệ thống lập kế hoạch cứng nhắc nào.

---

**Câu hỏi 2: Vòng lặp lặp được cấu trúc ra sao?**
_Đồng bộ hay bất đồng bộ? Đơn luồng hay đa luồng?_

Vòng lặp chính trong `query.ts` là **đồng bộ về mặt logic** (một bước tại một thời điểm) nhưng **bất đồng bộ về mặt triển khai** (sử dụng async/await để không chặn I/O). Các tool call được thực thi tuần tự theo mặc định, nhưng hệ thống có thể ủy quyền song song cho các subagent thông qua `AgentTool`.

---

**Câu hỏi 3: Chính sách an toàn nào được áp dụng?**
_Phê duyệt từng hành động hay ranh giới được xác định trước?_

Claude Code áp dụng **mô hình ranh giới phân tầng**. Thay vì hỏi người dùng mỗi lần thực hiện một hành động, hệ thống xác định trước các vùng mà agent có thể hoạt động tự do. Bảy chế độ phân quyền — từ `default` (hỏi từng hành động nguy hiểm) đến `bypassPermissions` (tin tưởng hoàn toàn) — cho phép người dùng và operator điều chỉnh mức độ tự chủ phù hợp với ngữ cảnh.

---

**Câu hỏi 4: Bề mặt mở rộng được phân vùng thế nào?**
_Ai có thể thêm công cụ mới? Với quyền gì?_

Claude Code cung cấp **bốn cơ chế mở rộng** với các mức độ tin tưởng khác nhau:

- **MCP (Model Context Protocol)**: Tích hợp công cụ bên ngoài qua giao thức chuẩn
- **Plugins**: Mở rộng do operator kiểm soát
- **Skills**: Tập lệnh có thể tái sử dụng do người dùng định nghĩa
- **Hooks**: Điểm can thiệp vào vòng lặp chính

Mỗi cơ chế hoạt động trong phân cấp phân quyền — công cụ bên ngoài không tự động nhận quyền của hệ thống cốt lõi.

---

**Câu hỏi 5: Ngữ cảnh được quản lý ra sao?**
_Khi cửa sổ ngữ cảnh đầy, hệ thống làm gì?_

Claude Code sử dụng **pipeline nén ngữ cảnh năm tầng** trong `compact.ts`. Thay vì cắt bỏ lịch sử một cách mù quáng, hệ thống ưu tiên giữ lại thông tin có giá trị nhất — kết quả tool, thông báo lỗi, quyết định quan trọng — trong khi nén hoặc loại bỏ các phần ít quan trọng hơn. Quá trình nén tự động được kích hoạt khi ngữ cảnh tiếp cận ngưỡng giới hạn.

---

**Câu hỏi 6: Công việc được ủy quyền qua các subagent như thế nào?**
_Agent chính và subagent phối hợp ra sao?_

`AgentTool` cho phép agent chính **ủy quyền các tác vụ con** cho các phiên bản agent riêng biệt, mỗi phiên bản có cửa sổ ngữ cảnh độc lập. Điều này giải quyết vấn đề giới hạn ngữ cảnh cho các tác vụ phức tạp — thay vì cố gắng giữ toàn bộ lịch sử trong một cửa sổ, hệ thống phân tách công việc thành các phần có thể quản lý được. `runAgent.ts` quản lý vòng đời của mỗi subagent với 21 tham số cấu hình.

---

**Câu hỏi 7: Phiên làm việc được lưu trữ ra sao?**
_Lịch sử được ghi lại như thế nào để hỗ trợ tiếp tục và kiểm tra?_

`history.ts` triển khai **lưu trữ append-only** — mỗi hành động được ghi thêm vào cuối nhật ký, không bao giờ ghi đè. Điều này tạo ra một audit trail đầy đủ cho phép: tiếp tục phiên sau khi bị gián đoạn, kiểm tra lại toàn bộ lịch sử hành động, và gỡ lỗi khi có sự cố. Đây là lựa chọn có chủ ý nhằm ưu tiên **độ tin cậy và khả năng kiểm tra** hơn hiệu quả lưu trữ.

---

### 3.4 Ví Dụ Xuyên Suốt: "Sửa test thất bại trong `auth.test.ts`"

Để minh họa cách các thành phần phối hợp, hãy theo dõi yêu cầu đơn giản này qua từng tầng kiến trúc:

**Bước 1 — Entry Point:** `main.tsx` nhận yêu cầu, xác định đây là chế độ CLI tương tác, khởi tạo phiên mới.

**Bước 2 — Agent Loop:** `query.ts` gửi yêu cầu đến model cùng với ngữ cảnh ban đầu (thư mục làm việc, cấu hình CLAUDE.md nếu có).

**Bước 3 — Tool Invocation:** Model quyết định đọc tệp `auth.test.ts` trước. Yêu cầu `FileReadTool` được tạo ra.

**Bước 4 — Permission Check:** Hệ thống phân quyền kiểm tra: đọc tệp có được phép trong chế độ hiện tại không? → Có. Thực thi tool.

**Bước 5 — Context Update:** Nội dung tệp được thêm vào ngữ cảnh. Model phân tích lỗi, quyết định chạy test để xem thông báo lỗi thực tế.

**Bước 6 — Bash Tool:** Model yêu cầu `BashTool` chạy `npm test auth.test.ts`. Hệ thống phân quyền kiểm tra: lệnh shell có được phép không? → Tùy chế độ (hỏi người dùng nếu ở chế độ default).

**Bước 7 — Iterative Repair:** Model xem kết quả test, xác định nguyên nhân lỗi, đề xuất sửa đổi qua `FileEditTool`, chạy lại test, lặp lại cho đến khi test pass.

**Bước 8 — Context Management:** Nếu lịch sử tương tác trở nên quá dài, `compact.ts` tự động nén — giữ lại thông báo lỗi và các quyết định sửa đổi quan trọng.

**Bước 9 — Session Storage:** Mỗi hành động được ghi vào `history.ts` theo kiểu append-only.

**Bước 10 — Completion:** Khi tất cả test pass, model tuyên bố hoàn thành và vòng lặp kết thúc.

---

## 4. Hệ Thống Phân Quyền (Permission System)

Hệ thống phân quyền là một trong những thành phần phức tạp và quan trọng nhất của Claude Code. Nó giải quyết câu hỏi trung tâm: _làm thế nào để cho phép agent hoạt động tự chủ mà không mất đi sự kiểm soát của con người?_

---

### 4.1 Vấn Đề Cần Giải Quyết

Khi Anthropic phân tích dữ liệu sử dụng thực tế, họ phát hiện một nghịch lý: người dùng phê duyệt **93% các lời nhắc phân quyền** mà không thực sự xem xét kỹ. Điều này có nghĩa là hệ thống hỏi-từng-hành-động không thực sự bảo vệ — nó chỉ tạo ra ảo giác kiểm soát trong khi làm chậm quy trình làm việc và khiến người dùng mất tập trung.

Giải pháp của Claude Code không phải là loại bỏ sự kiểm soát của con người, mà là **tái cấu trúc nó**: thay vì hỏi về từng hành động, hệ thống để con người xác định _ranh giới_ — và trong ranh giới đó, agent hoạt động tự do.

---

### 4.2 Bảy Chế Độ Phân Quyền

Claude Code triển khai bảy chế độ phân quyền riêng biệt, được định nghĩa trong `types/permissions.ts`:

| Chế độ                  | Mô tả                                             | Trường hợp sử dụng              |
| ----------------------- | ------------------------------------------------- | ------------------------------- |
| **`default`**           | Hỏi người dùng trước các hành động nguy hiểm      | Sử dụng tương tác thông thường  |
| **`acceptEdits`**       | Tự động chấp nhận chỉnh sửa tệp, vẫn hỏi về shell | Tin tưởng việc chỉnh sửa mã     |
| **`autoEdit`**          | Tự động hóa chỉnh sửa tệp hoàn toàn               | Tác vụ chỉnh sửa hàng loạt      |
| **`plan`**              | Chỉ lập kế hoạch, không thực thi                  | Xem xét trước khi hành động     |
| **`auto`**              | Tự chủ hoàn toàn với bộ phân loại ML              | CI/CD và pipeline tự động       |
| **`bypassPermissions`** | Bỏ qua toàn bộ kiểm tra phân quyền                | Môi trường sandbox đáng tin cậy |
| **`sandbox`**           | Giới hạn vào môi trường cô lập                    | Thử nghiệm an toàn              |

Các chế độ này không phải là nhị phân (được phép / không được phép) mà là **một phổ liên tục** từ kiểm soát tối đa đến tự chủ tối đa. Người dùng và operator lựa chọn điểm trên phổ này phù hợp với ngữ cảnh và mức độ tin tưởng của họ.

---

### 4.3 Bộ Phân Loại ML trong Auto-Mode

Chế độ `auto` là trường hợp thú vị nhất về mặt kỹ thuật. Khi agent hoạt động hoàn toàn tự chủ — ví dụ trong pipeline CI/CD — không có con người nào để hỏi. Hệ thống cần tự quyết định hành động nào an toàn để thực hiện mà không cần phê duyệt.

Claude Code giải quyết điều này bằng một **bộ phân loại dựa trên học máy** (ML-based classifier) hoạt động song song với hệ thống quy tắc truyền thống:

**Hệ thống quy tắc** xử lý các trường hợp rõ ràng:

- Đọc tệp → luôn được phép
- Ghi vào `/etc/passwd` → luôn bị từ chối
- Xóa toàn bộ thư mục gốc → luôn bị từ chối

**Bộ phân loại ML** xử lý các trường hợp mơ hồ nằm giữa hai thái cực trên. Nó đánh giá ngữ cảnh của hành động — không chỉ bản thân hành động — để quyết định mức độ rủi ro. Ví dụ, lệnh `rm -rf build/` trong thư mục dự án là bình thường; cùng lệnh đó trong thư mục gốc hệ thống là nguy hiểm.

Mô hình mối đe dọa của auto-mode nhắm đến bốn danh mục rủi ro cụ thể:

1. **Hành vi quá hăng hái (Overeager behavior):** Agent làm quá nhiều so với yêu cầu — ví dụ xóa tệp không liên quan khi dọn dẹp thư mục.
2. **Lỗi vô ý (Honest mistakes):** Agent hiểu sai yêu cầu và thực hiện hành động không mong muốn một cách thành thật.
3. **Tấn công prompt injection:** Mã độc trong tệp hoặc đầu vào bên ngoài cố gắng thay đổi hành vi của agent.
4. **Lệch lạc mô hình (Model misalignment):** Mô hình nền tảng hoạt động theo cách không nhất quán với mục đích thiết kế.

---

### 4.4 Đánh Giá Quy Tắc Phân Quyền

Quy trình đánh giá một hành động cụ thể có được phép hay không diễn ra trong `utils/permissions/` theo thứ tự ưu tiên:

```
1. Kiểm tra chế độ hiện tại (bypassPermissions? → cho phép tất cả)
2. Kiểm tra quy tắc cứng (danh sách đen tuyệt đối)
3. Kiểm tra quy tắc người dùng (cấu hình từ CLAUDE.md)
4. Kiểm tra quy tắc operator (cấu hình từ môi trường triển khai)
5. Chạy bộ phân loại ML (nếu ở chế độ auto)
6. Hỏi người dùng (nếu ở chế độ default/interactive)
```

Thứ tự này phản ánh hệ thống phân cấp principal: Anthropic đặt ra các giới hạn tuyệt đối không thể vượt qua, operator tinh chỉnh trong giới hạn đó, và người dùng điều chỉnh thêm trong phạm vi operator cho phép.

---

### 4.5 Hook Phân Quyền trong UI

`hooks/useCanUseTool.tsx` là điểm kết nối giữa hệ thống phân quyền và giao diện người dùng. Khi một tool call được yêu cầu, hook này:

1. Truy vấn hệ thống phân quyền để biết hành động có cần phê duyệt không
2. Nếu cần → hiển thị prompt cho người dùng và chờ phản hồi
3. Nếu không cần → thực thi ngay lập tức
4. Ghi lại quyết định vào audit log

Thiết kế này đảm bảo rằng **mọi hành động đều đi qua cùng một điểm kiểm soát** — không có đường tắt nào có thể bỏ qua hệ thống phân quyền ngoại trừ chế độ `bypassPermissions` được cấu hình rõ ràng.

---

### 4.6 Đánh Đổi Thiết Kế

Hệ thống phân quyền bảy chế độ thể hiện một đánh đổi có chủ ý:

**Lợi ích:**

- Linh hoạt cho nhiều ngữ cảnh triển khai khác nhau (từ tương tác cá nhân đến CI/CD tự động)
- Ranh giới rõ ràng thay vì phê duyệt từng hành động mệt mỏi
- Bộ phân loại ML xử lý được các trường hợp mơ hồ mà quy tắc cứng không thể

**Hạn chế:**

- Độ phức tạp cao hơn so với hệ thống nhị phân đơn giản
- Bộ phân loại ML có thể mắc lỗi trong các trường hợp biên chưa gặp
- Người dùng cần hiểu sự khác biệt giữa các chế độ để cấu hình đúng

Đây là ví dụ điển hình về cách giá trị **Quyền Quyết Định của Con Người** và **An Toàn** đôi khi tạo ra căng thẳng với nhau — và cách Claude Code giải quyết căng thẳng đó không phải bằng cách chọn một bên, mà bằng cách cung cấp một phổ lựa chọn cho phép mỗi người dùng tự cân bằng theo nhu cầu của mình.

---

### 4.7 Ví Dụ Xuyên Suốt

Quay lại tác vụ _"Sửa test thất bại trong `auth.test.ts`"_:

- **Đọc tệp** `auth.test.ts` → chế độ `default` cho phép ngay, không hỏi
- **Chạy** `npm test` → chế độ `default` hỏi người dùng lần đầu; nếu người dùng phê duyệt và chọn "luôn cho phép lệnh này", quy tắc được lưu lại cho các lần sau
- **Chỉnh sửa** `auth.ts` → chế độ `default` hỏi; chế độ `acceptEdits` tự động cho phép
- **Nếu ở chế độ `auto`** (ví dụ trong CI): bộ phân loại ML đánh giá cả ba hành động trên và cho phép tất cả vì chúng nằm trong phạm vi dự án và không có rủi ro hệ thống

---

## 5. Hệ Thống Công Cụ (Tool System)

Nếu hệ thống phân quyền kiểm soát _những gì được phép làm_, thì hệ thống công cụ xác định _những gì có thể làm_. Đây là ranh giới năng lực của agent — tập hợp các hành động mà mô hình có thể yêu cầu harness thực thi trong thế giới thực.

---

### 5.1 Triết Lý Thiết Kế Công Cụ

Claude Code xây dựng hệ thống công cụ dựa trên một nguyên tắc quan trọng: **công cụ là giao diện giữa lý luận và thực thi**. Mô hình ngôn ngữ giỏi suy nghĩ và lập kế hoạch, nhưng không thể trực tiếp chạm vào thế giới thực — nó chỉ có thể _yêu cầu_ một công cụ thực hiện điều đó. Hệ thống công cụ là lớp dịch thuật giữa ý định của mô hình và hành động trong hệ thống.

Mỗi công cụ trong Claude Code được triển khai như một module độc lập với bốn thành phần bắt buộc:

- **Schema:** Định nghĩa đầu vào và đầu ra theo chuẩn JSON Schema
- **Mô tả (Description):** Giải thích cho mô hình biết khi nào nên dùng công cụ này và cách dùng đúng
- **Yêu cầu phân quyền (Permission requirements):** Công cụ này cần mức phân quyền nào
- **Logic thực thi (Execution logic):** Mã thực sự chạy khi công cụ được gọi

Thiết kế này đảm bảo rằng **mọi công cụ đều tự mô tả** — mô hình không cần được huấn luyện riêng về từng công cụ mà học cách sử dụng chúng từ mô tả trong ngữ cảnh.

---

### 5.2 Bốn Danh Mục Công Cụ

Khoảng 42 công cụ trong thư mục `tools/` được tổ chức thành bốn danh mục chức năng:

---

**Danh mục 1: Công Cụ Filesystem**

Đây là nhóm công cụ được sử dụng nhiều nhất, cho phép agent tương tác với hệ thống tệp:

| Công cụ         | Chức năng                                             |
| --------------- | ----------------------------------------------------- |
| `FileReadTool`  | Đọc nội dung tệp, hỗ trợ đọc theo phạm vi dòng        |
| `FileEditTool`  | Chỉnh sửa tệp hiện có bằng cách thay thế chuỗi cụ thể |
| `FileWriteTool` | Tạo tệp mới hoặc ghi đè toàn bộ tệp                   |
| `GlobTool`      | Tìm tệp theo pattern (ví dụ `**/*.ts`)                |
| `GrepTool`      | Tìm kiếm nội dung trong tệp theo regex                |

Thiết kế đáng chú ý của `FileEditTool`: thay vì cho phép ghi đè toàn bộ tệp tùy ý, nó yêu cầu mô hình chỉ định **chuỗi cần thay thế** và **chuỗi thay thế**. Điều này buộc mô hình phải đọc nội dung thực tế trước khi chỉnh sửa, giảm nguy cơ ghi đè nhầm.

---

**Danh mục 2: Công Cụ Thực Thi**

Cho phép agent chạy lệnh và tương tác với môi trường hệ thống:

| Công cụ          | Chức năng                               |
| ---------------- | --------------------------------------- |
| `BashTool`       | Chạy lệnh shell tùy ý                   |
| `PowerShellTool` | Chạy lệnh PowerShell (chỉ trên Windows) |
| `WebFetchTool`   | Tải nội dung từ URL                     |
| `WebSearchTool`  | Tìm kiếm web                            |

`BashTool` là công cụ mạnh nhất và nguy hiểm nhất trong hệ thống — nó có thể chạy bất kỳ lệnh nào. Đây là lý do tại sao nó có yêu cầu phân quyền cao nhất và thường kích hoạt lời nhắc xác nhận trong chế độ `default`.

---

**Danh mục 3: Công Cụ Agent và Điều Phối**

Cho phép agent tạo ra và quản lý các subagent:

| Công cụ          | Chức năng                                         |
| ---------------- | ------------------------------------------------- |
| `AgentTool`      | Khởi động subagent với ngữ cảnh và mục tiêu riêng |
| `SkillTool`      | Gọi các skill được định nghĩa sẵn                 |
| `TaskCreateTool` | Tạo tác vụ mới (cần feature flag `todoV2`)        |
| `TaskGetTool`    | Truy vấn trạng thái tác vụ                        |
| `TaskUpdateTool` | Cập nhật trạng thái tác vụ                        |
| `TaskListTool`   | Liệt kê các tác vụ hiện có                        |

---

**Danh mục 4: Công Cụ Môi Trường và Cấu Hình**

Cho phép agent truy vấn và cấu hình môi trường của mình:

| Công cụ             | Chức năng                                                   |
| ------------------- | ----------------------------------------------------------- |
| `ConfigTool`        | Đọc và ghi cấu hình (chỉ trong môi trường nội bộ Anthropic) |
| `EnterWorktreeTool` | Chuyển sang Git worktree khác (cần feature flag `worktree`) |
| `ToolSearchTool`    | Tìm kiếm công cụ phù hợp theo mô tả                         |
| `SleepTool`         | Tạm dừng thực thi trong một khoảng thời gian                |
| `MonitorTool`       | Giám sát trạng thái hệ thống                                |

---

### 5.3 Tính Khả Dụng Có Điều Kiện

Một trong những quyết định thiết kế tinh tế nhất của Claude Code là **không phải mọi công cụ đều luôn có sẵn**. Hàm `getAllBaseTools()` trong `tools.ts` xây dựng bộ công cụ khác nhau tùy theo bốn yếu tố:

**Yếu tố 1 — Chế độ hoạt động:**
Chế độ đơn giản (simple mode) chỉ cung cấp ba công cụ cốt lõi: `BashTool`, `FileReadTool`, và `FileEditTool`. Chế độ đầy đủ cung cấp 40+ công cụ.

**Yếu tố 2 — Môi trường:**

- `GlobTool` và `GrepTool` bị vô hiệu hóa trong chế độ embedded (nhúng vào IDE)
- `PowerShellTool` chỉ có trên Windows
- `ConfigTool` chỉ có trong môi trường nội bộ Anthropic

**Yếu tố 3 — Feature flags:**

- `TaskCreate/Get/Update/List` cần flag `todoV2`
- `EnterWorktreeTool` cần flag `worktree`
- `TeamTools` cần flag `swarms`
- `ToolSearchTool` cần flag riêng

**Yếu tố 4 — Kiểm tra null:**
Một số công cụ như `SuggestBackgroundPRTool`, `WebBrowserTool`, `RemoteTriggerTool` chỉ được thêm vào nếu các dependency tương ứng của chúng không null — tức là chỉ khả dụng khi có đủ cơ sở hạ tầng hỗ trợ.

Thiết kế này phản ánh nguyên tắc **tối thiểu hóa bề mặt tấn công**: mô hình chỉ thấy những công cụ thực sự có thể sử dụng trong ngữ cảnh hiện tại, giảm cả nguy cơ nhầm lẫn lẫn nguy cơ lạm dụng.

---

### 5.4 Cách Mô Hình Học Sử Dụng Công Cụ

Mỗi công cụ đi kèm với một mô tả chi tiết được đưa vào system prompt. Mô tả này không chỉ giải thích _công cụ làm gì_ mà còn hướng dẫn _khi nào nên dùng_ và _những lỗi phổ biến cần tránh_.

Ví dụ, mô tả của `FileEditTool` bao gồm:

- Giải thích rằng nó chỉ thay thế chuỗi cụ thể, không ghi đè toàn bộ tệp
- Cảnh báo rằng chuỗi cần thay thế phải khớp chính xác với nội dung thực tế trong tệp
- Hướng dẫn đọc tệp trước bằng `FileReadTool` nếu chưa biết nội dung chính xác
- Ví dụ về các trường hợp sử dụng phổ biến

Điều này cho thấy mô tả công cụ không chỉ là tài liệu — nó là **hướng dẫn hành vi** định hình cách mô hình lý luận về việc sử dụng công cụ.

---

### 5.5 StreamingToolExecutor và Thực Thi Song Song

`services/tools/StreamingToolExecutor` quản lý việc thực thi tool call với hai tính năng quan trọng:

**Streaming output:** Kết quả từ các công cụ chạy lâu (như `BashTool` chạy test suite) được truyền về theo từng phần thay vì chờ đến khi hoàn tất. Điều này cho phép người dùng theo dõi tiến độ theo thời gian thực và ngắt nếu cần.

**Điều phối song song có kiểm soát:** `toolOrchestration` trong `services/tools/` cho phép một số tool call được thực thi đồng thời khi chúng độc lập với nhau — ví dụ đọc nhiều tệp cùng lúc. Tuy nhiên, các tool call có thể ảnh hưởng lẫn nhau (như chỉnh sửa cùng một tệp) vẫn được thực thi tuần tự để đảm bảo tính nhất quán.

---

### 5.6 Ví Dụ Xuyên Suốt

Với tác vụ _"Sửa test thất bại trong `auth.test.ts`"_, chuỗi tool call điển hình sẽ là:

```
1. FileReadTool("auth.test.ts")          → Đọc nội dung test
2. FileReadTool("auth.ts")               → Đọc file nguồn
3. BashTool("npm test auth.test.ts")     → Chạy test, xem lỗi
4. FileEditTool("auth.ts", ...)          → Sửa lỗi được phát hiện
5. BashTool("npm test auth.test.ts")     → Chạy lại test để xác nhận
6. [Lặp bước 4-5 nếu vẫn còn lỗi]
```

Mỗi bước đi qua hệ thống phân quyền trước khi thực thi. Kết quả của mỗi bước được thêm vào ngữ cảnh để mô hình có thể lý luận về bước tiếp theo. Đây chính là vòng lặp _"thu thập ngữ cảnh → thực hiện hành động → xác minh kết quả"_ trong thực tế.

---

## 6. Quản Lý Ngữ Cảnh (Context Management)

Ngữ cảnh là tài nguyên khan hiếm nhất trong bất kỳ hệ thống agent nào. Mô hình ngôn ngữ lớn chỉ có thể "nhìn thấy" những gì nằm trong cửa sổ ngữ cảnh của nó — và cửa sổ đó có giới hạn cứng. Khi một tác vụ phức tạp tích lũy lịch sử công cụ, kết quả thực thi, và các vòng lặp sửa lỗi, ngữ cảnh nhanh chóng trở nên quá tải. Phần này phân tích cách Claude Code giải quyết vấn đề này.

---

### 6.1 Tại Sao Quản Lý Ngữ Cảnh Là Thách Thức Khó

Quản lý ngữ cảnh trong coding agent khó hơn trong chatbot thông thường vì ba lý do:

**Thứ nhất — Kết quả công cụ rất lớn:** Đầu ra của `BashTool` có thể là hàng nghìn dòng log. Nội dung của một tệp mã nguồn lớn có thể chiếm phần lớn cửa sổ ngữ cảnh. Không giống như tin nhắn người dùng ngắn gọn, kết quả công cụ không có giới hạn tự nhiên về kích thước.

**Thứ hai — Không phải mọi thông tin đều có giá trị như nhau:** Thông báo lỗi từ lần chạy test thứ ba quan trọng hơn nội dung đầy đủ của tệp đã đọc ở bước đầu. Quyết định sửa đổi kiến trúc quan trọng hơn log debug chi tiết. Hệ thống cần phân biệt được thông tin _cần giữ lại_ và thông tin _có thể nén hoặc loại bỏ_.

**Thứ ba — Mất ngữ cảnh gây ra lỗi nghiêm trọng:** Nếu agent "quên" rằng nó đã thử một cách tiếp cận và thất bại, nó có thể lặp lại cùng một lỗi. Nếu nó quên các ràng buộc đã được người dùng đặt ra, nó có thể vi phạm chúng. Mất ngữ cảnh không chỉ làm chậm tác vụ — nó có thể khiến tác vụ thất bại hoàn toàn.

---

### 6.2 Pipeline Nén Ngữ Cảnh Năm Tầng

Claude Code triển khai một pipeline nén ngữ cảnh tinh vi trong `compact.ts` và `services/compact/`. Pipeline này hoạt động theo năm tầng theo thứ tự ưu tiên:

---

**Tầng 1 — Phát hiện ngưỡng (Threshold Detection)**

Hệ thống liên tục theo dõi tỷ lệ sử dụng ngữ cảnh. Khi ngữ cảnh vượt qua một ngưỡng cấu hình được (thường là 80–90% dung lượng tối đa), quá trình nén tự động được kích hoạt. Ngưỡng này được đặt trước khi đầy hoàn toàn để đảm bảo còn đủ không gian cho vòng lặp nén chính nó.

Feature flag `CONTEXT_COLLAPSE` kiểm soát hành vi này — cho phép các bản build khác nhau có chiến lược nén khác nhau.

---

**Tầng 2 — Phân loại và ưu tiên nội dung (Content Classification and Prioritization)**

Trước khi nén, hệ thống phân loại từng phần của ngữ cảnh theo mức độ quan trọng:

| Loại nội dung                   | Mức ưu tiên                 | Lý do                                       |
| ------------------------------- | --------------------------- | ------------------------------------------- |
| System prompt và hướng dẫn      | Tối cao — không bao giờ nén | Định nghĩa hành vi cơ bản của agent         |
| Yêu cầu người dùng gốc          | Rất cao                     | Mục tiêu cốt lõi cần hoàn thành             |
| Thông báo lỗi gần đây           | Cao                         | Cần thiết để sửa lỗi                        |
| Quyết định kiến trúc quan trọng | Cao                         | Tránh lặp lại các cách tiếp cận đã thất bại |
| Kết quả công cụ gần đây         | Trung bình                  | Ngữ cảnh tức thời cho bước tiếp theo        |
| Nội dung tệp đầy đủ đã đọc      | Thấp                        | Có thể đọc lại nếu cần                      |
| Log debug chi tiết              | Rất thấp                    | Chỉ cần tóm tắt là đủ                       |
| Lịch sử công cụ cũ              | Thấp nhất                   | Có thể loại bỏ hoặc nén mạnh                |

---

**Tầng 3 — Tóm tắt thông minh (Intelligent Summarization)**

Thay vì cắt bỏ nội dung thô, hệ thống sử dụng chính mô hình ngôn ngữ để tóm tắt các phần có thể nén. Quá trình này tạo ra một _bản tóm tắt ngữ cảnh_ — một đoạn văn ngắn gọn ghi lại:

- Những gì đã được thực hiện cho đến nay
- Những gì đã thành công và thất bại
- Các quyết định quan trọng đã được đưa ra
- Trạng thái hiện tại của tác vụ

Bản tóm tắt này thay thế phần lớn lịch sử chi tiết, giải phóng không gian ngữ cảnh trong khi vẫn bảo tồn thông tin thiết yếu.

---

**Tầng 4 — Xây dựng lại ngữ cảnh sau nén (Post-Compaction Context Reconstruction)**

Sau khi nén, hàm `buildPostCompactMessages()` trong `services/compact/` xây dựng lại ngữ cảnh theo cấu trúc tối ưu:

```
[System prompt]
[Bản tóm tắt ngữ cảnh đã nén]
[Các tin nhắn quan trọng được giữ nguyên]
[Kết quả công cụ gần đây]
[Tin nhắn người dùng mới nhất]
```

Cấu trúc này đảm bảo rằng mô hình luôn có đủ thông tin để tiếp tục tác vụ một cách nhất quán mà không cần biết quá trình nén đã diễn ra.

---

**Tầng 5 — Nén tự động tích hợp (Auto-Compact Integration)**

`autoCompact` trong `services/compact/` tích hợp toàn bộ pipeline vào vòng lặp agent chính một cách trong suốt. Từ góc nhìn của mô hình, quá trình nén gần như vô hình — nó chỉ thấy rằng ngữ cảnh đột nhiên ngắn hơn và có thêm một bản tóm tắt ở đầu.

---

### 6.3 Năm Bộ Định Hình Ngữ Cảnh (Context Shapers)

Ngoài pipeline nén, `query.ts` triển khai năm _bộ định hình ngữ cảnh_ (context shapers) — các cơ chế kiểm soát những gì được đưa vào ngữ cảnh ngay từ đầu, trước khi nén trở nên cần thiết:

**Bộ định hình 1 — Lựa chọn lịch sử (History Selection):**
Không phải toàn bộ lịch sử phiên đều được đưa vào mỗi lần gọi mô hình. Hệ thống chọn lọc các tin nhắn liên quan nhất dựa trên loại và thời gian.

**Bộ định hình 2 — Nội dung CLAUDE.md:**
Tệp cấu hình `CLAUDE.md` của dự án được đưa vào đầu ngữ cảnh, cung cấp thông tin dự án cụ thể như quy ước mã, kiến trúc, và các hướng dẫn đặc biệt.

**Bộ định hình 3 — Kết quả công cụ có chọn lọc:**
Kết quả công cụ quá dài được cắt bớt hoặc tóm tắt trước khi đưa vào ngữ cảnh. Ví dụ, đầu ra của lệnh bash dài hơn một ngưỡng nhất định sẽ chỉ hiển thị phần đầu và phần cuối.

**Bộ định hình 4 — Bộ nhớ từ `memdir/`:**
`QueryEngine.ts` nhập từ `memdir/` để lắp ráp bộ nhớ và prompt — cho phép một số thông tin quan trọng được lưu trữ dai hơn và được đưa vào ngữ cảnh một cách có chọn lọc.

**Bộ định hình 5 — Siêu dữ liệu phiên (Session Metadata):**
Thông tin về phiên làm việc hiện tại — thư mục làm việc, công cụ đang hoạt động, trạng thái phiên — được đưa vào dưới dạng siêu dữ liệu có cấu trúc.

---

### 6.4 Đánh Đổi Thiết Kế

Pipeline nén ngữ cảnh của Claude Code thể hiện một số đánh đổi quan trọng:

**Chi phí tính toán của tóm tắt thông minh:** Sử dụng mô hình để tóm tắt ngữ cảnh có nghĩa là mỗi lần nén tốn thêm token và thời gian. Đây là chi phí có chủ ý — chất lượng tóm tắt tốt hơn nhiều so với cắt bỏ cơ học, và chi phí này được trả một lần thay vì lặp đi lặp lại.

**Rủi ro mất thông tin:** Dù có phân loại thông minh, quá trình nén vẫn có thể loại bỏ thông tin mà về sau hóa ra quan trọng. Đây là lý do tại sao session storage theo kiểu append-only trong `history.ts` quan trọng — nếu cần, toàn bộ lịch sử thô vẫn có thể được truy xuất.

**Vô hình với mô hình:** Việc mô hình không "biết" rằng nén đã xảy ra vừa là ưu điểm (tránh hành vi bù đắp kỳ lạ) vừa là nhược điểm (mô hình không thể yêu cầu thông tin đã bị nén nếu thực sự cần).

---

### 6.5 Ví Dụ Xuyên Suốt

Với tác vụ _"Sửa test thất bại trong `auth.test.ts`"_, quản lý ngữ cảnh hoạt động như sau:

Giả sử việc sửa lỗi mất nhiều vòng lặp hơn dự kiến — mô hình đã thử năm cách tiếp cận khác nhau, mỗi lần chạy test và xem log lỗi dài. Sau vòng lặp thứ ba, ngữ cảnh đạt 85% dung lượng:

```
Trước nén:
- System prompt: 2,000 token
- Lịch sử đầy đủ 3 vòng lặp: 45,000 token
- Log test chi tiết: 12,000 token
- Nội dung tệp đã đọc: 8,000 token
Tổng: ~67,000 token (85% của 80,000)

Sau nén:
- System prompt: 2,000 token (giữ nguyên)
- Bản tóm tắt: "Đã thử 3 cách: (1) sửa mock setup → thất bại vì X,
  (2) cập nhật assertion → thất bại vì Y, (3) refactor auth flow
  → thất bại vì Z. Hiện đang ở trạng thái [...]": 500 token
- Kết quả test gần nhất: 3,000 token
- Tệp hiện tại đang chỉnh sửa: 2,000 token
Tổng: ~7,500 token (< 10% dung lượng)
```

Agent tiếp tục với đủ ngữ cảnh để tránh lặp lại các cách đã thất bại, trong khi cửa sổ ngữ cảnh được giải phóng cho các vòng lặp tiếp theo.

---

## 8. Ủy Quyền và Điều Phối Subagent (Subagent Delegation and Orchestration)

Khi một tác vụ trở nên quá phức tạp để xử lý trong một cửa sổ ngữ cảnh duy nhất — hoặc khi các phần của tác vụ có thể được thực hiện song song — Claude Code sử dụng cơ chế ủy quyền subagent. Đây là một trong những thành phần kiến trúc tinh vi nhất của hệ thống, cho phép agent chính phân tách công việc và điều phối nhiều phiên agent độc lập.

---

### 8.1 Vấn Đề Cần Giải Quyết

Hãy tưởng tượng một tác vụ như: _"Refactor toàn bộ hệ thống xác thực, cập nhật tất cả các test liên quan, cập nhật tài liệu, và đảm bảo không có regression nào trong các module phụ thuộc."_

Tác vụ này có một số đặc điểm khiến nó khó xử lý trong một vòng lặp agent đơn lẻ:

**Vấn đề 1 — Giới hạn ngữ cảnh:** Toàn bộ lịch sử của một tác vụ lớn như vậy — bao gồm nội dung tệp, kết quả test, log lỗi, và các vòng lặp sửa đổi — sẽ nhanh chóng vượt quá dung lượng cửa sổ ngữ cảnh ngay cả sau khi nén.

**Vấn đề 2 — Sự phụ thuộc có cấu trúc:** Tác vụ tự nhiên phân tách thành các phần tương đối độc lập: refactor mã nguồn, cập nhật test, viết tài liệu, kiểm tra regression. Mỗi phần có thể được thực hiện bởi một agent chuyên biệt.

**Vấn đề 3 — Cơ hội song song hóa:** Một số phần có thể chạy đồng thời — ví dụ kiểm tra regression trong module A và module B không phụ thuộc vào nhau.

**Vấn đề 4 — Chuyên môn hóa ngữ cảnh:** Một agent tập trung vào tài liệu có thể nhận ngữ cảnh tối ưu cho nhiệm vụ đó mà không bị phân tán bởi chi tiết triển khai của refactor.

---

### 8.2 AgentTool — Cổng Vào Ủy Quyền

`AgentTool.tsx` là công cụ cho phép agent chính khởi động các subagent. Từ góc nhìn của mô hình, gọi `AgentTool` không khác gì gọi `BashTool` hay `FileReadTool` — nó chỉ là một công cụ với đầu vào và đầu ra rõ ràng. Nhưng phía sau, điều xảy ra phức tạp hơn nhiều.

**Đầu vào của AgentTool:**

```
- task: Mô tả tác vụ cần ủy quyền
- context: Thông tin ngữ cảnh cần truyền cho subagent
- tools: Danh sách công cụ subagent được phép sử dụng
- constraints: Các ràng buộc và giới hạn cụ thể
- timeout: Thời gian tối đa cho phép
```

**Đầu ra của AgentTool:**

```
- result: Kết quả cuối cùng của tác vụ được ủy quyền
- summary: Tóm tắt những gì subagent đã thực hiện
- artifacts: Các tệp hoặc dữ liệu được tạo ra
- status: Thành công / Thất bại / Timeout
```

Thiết kế này đảm bảo rằng agent chính chỉ nhận **kết quả được cô đọng**, không phải toàn bộ lịch sử chi tiết của subagent. Điều này giải quyết vấn đề ngữ cảnh: công việc chi tiết xảy ra trong cửa sổ ngữ cảnh riêng của subagent, còn agent chính chỉ cần biết tóm tắt.

---

### 8.3 runAgent.ts — Vòng Đời Subagent

`runAgent.ts` quản lý toàn bộ vòng đời của một subagent với **21 tham số cấu hình**. Đây là một trong những hàm phức tạp nhất trong codebase, phản ánh số lượng quyết định cần được đưa ra khi khởi tạo một phiên agent mới:

**Nhóm tham số 1 — Danh tính và ngữ cảnh:**

- Model nào được sử dụng (có thể khác với agent chính)
- System prompt nào được áp dụng
- Ngữ cảnh khởi đầu nào được truyền vào
- Thư mục làm việc nào được thiết lập

**Nhóm tham số 2 — Năng lực và giới hạn:**

- Tập công cụ nào subagent được phép sử dụng
- Chế độ phân quyền nào áp dụng
- Giới hạn token tối đa cho phiên
- Giới hạn số vòng lặp tối đa

**Nhóm tham số 3 — Hành vi và chiến lược:**

- Chiến lược nén ngữ cảnh nào được sử dụng
- Cách xử lý lỗi và retry
- Mức độ chi tiết của logging
- Cách báo cáo tiến độ về agent chính

**Nhóm tham số 4 — Tích hợp và điều phối:**

- Cách truyền kết quả về agent chính
- Cách xử lý timeout
- Cách đồng bộ hóa với các subagent khác đang chạy song song
- Hook nào được kích hoạt trong vòng đời subagent

---

### 8.4 Các Mô Hình Ủy Quyền

Claude Code hỗ trợ nhiều mô hình ủy quyền khác nhau tùy theo cấu trúc của tác vụ:

---

**Mô hình 1 — Tuần tự (Sequential):**
Agent chính ủy quyền các tác vụ theo thứ tự, mỗi tác vụ phụ thuộc vào kết quả của tác vụ trước.

```
Agent chính
    → Subagent A (refactor auth module)
    → [nhận kết quả A]
    → Subagent B (cập nhật test dựa trên kết quả A)
    → [nhận kết quả B]
    → Subagent C (viết tài liệu dựa trên kết quả A và B)
```

Phù hợp với tác vụ có phụ thuộc tuyến tính rõ ràng.

---

**Mô hình 2 — Song Song (Parallel):**
Agent chính khởi động nhiều subagent đồng thời cho các tác vụ độc lập nhau.

```
Agent chính
    → Subagent A (kiểm tra regression module 1) ─┐
    → Subagent B (kiểm tra regression module 2) ─┤→ [tổng hợp kết quả]
    → Subagent C (kiểm tra regression module 3) ─┘
```

Phù hợp với tác vụ có thể phân chia thành phần độc lập, giảm đáng kể thời gian thực hiện tổng thể.

---

**Mô hình 3 — Phân cấp (Hierarchical):**
Agent chính ủy quyền cho các subagent trung gian, mỗi subagent có thể ủy quyền tiếp cho các subagent cấp dưới.

```
Agent chính
    → Subagent A (điều phối việc refactor)
        → Subagent A1 (refactor module xác thực)
        → Subagent A2 (refactor module phân quyền)
    → Subagent B (điều phối việc kiểm tra)
        → Subagent B1 (test unit)
        → Subagent B2 (test tích hợp)
```

Phù hợp với các tác vụ quy mô lớn có cấu trúc phân cấp tự nhiên.

---

**Mô hình 4 — Chuyên gia (Specialist):**
Agent chính giữ vai trò điều phối, ủy quyền các phần chuyên biệt cho các subagent được cấu hình với ngữ cảnh và công cụ tối ưu cho từng nhiệm vụ.

```
Agent chính (điều phối)
    → Subagent chuyên gia mã (chỉ có FileEditTool, BashTool)
    → Subagent chuyên gia tài liệu (chỉ có FileReadTool, FileWriteTool)
    → Subagent chuyên gia kiểm tra (chỉ có BashTool, GrepTool)
```

Mỗi subagent nhận bộ công cụ tối thiểu cần thiết — thực thi nguyên tắc **đặc quyền tối thiểu** ở cấp độ ủy quyền.

---

### 8.5 Truyền Ngữ Cảnh Giữa Agent và Subagent

Một thách thức kỹ thuật quan trọng trong ủy quyền là: **làm thế nào để truyền đủ ngữ cảnh cho subagent mà không truyền quá nhiều?**

Claude Code giải quyết điều này theo ba cách:

**Cách 1 — Ngữ cảnh có chọn lọc (Selective Context):**
Agent chính không truyền toàn bộ lịch sử phiên của mình cho subagent. Thay vào đó, nó chọn lọc chỉ những thông tin mà subagent thực sự cần — kết quả liên quan, ràng buộc quan trọng, và mục tiêu cụ thể.

**Cách 2 — Tóm tắt ngữ cảnh (Context Summary):**
Đối với các tác vụ phức tạp hơn, agent chính tạo ra một bản tóm tắt ngữ cảnh trước khi ủy quyền — cô đọng những gì subagent cần biết thành định dạng súc tích.

**Cách 3 — Ngữ cảnh chia sẻ qua filesystem:**
Trong một số trường hợp, thay vì truyền dữ liệu lớn qua tham số, agent chính và subagent chia sẻ ngữ cảnh thông qua tệp tạm thời — đặc biệt hữu ích khi kết quả trung gian quá lớn để truyền trong tin nhắn.

---

### 8.6 Bảo Mật Trong Ủy Quyền

Ủy quyền tạo ra các bề mặt tấn công mới cần được xử lý cẩn thận:

**Rủi ro 1 — Leo thang đặc quyền:**
Subagent không được nhận nhiều quyền hơn agent chính đã có. `runAgent.ts` thực thi điều này bằng cách kiểm tra rằng tập công cụ của subagent là tập con của tập công cụ agent chính.

**Rủi ro 2 — Prompt injection qua kết quả:**
Kết quả từ subagent có thể chứa nội dung độc hại cố gắng thao túng agent chính. Hệ thống xử lý điều này bằng cách đối xử với kết quả subagent như đầu vào không đáng tin cậy — tương tự cách kết quả công cụ được xử lý.

**Rủi ro 3 — Tài nguyên không giới hạn:**
Một subagent không có giới hạn có thể tiêu thụ lượng token và thời gian không kiểm soát được. Tham số `timeout` và `max_tokens` trong `runAgent.ts` đặt ra các giới hạn cứng cho mỗi subagent.

**Rủi ro 4 — Vòng lặp ủy quyền vô hạn:**
Subagent không được tạo ra các subagent đệ quy vô hạn. Hệ thống theo dõi độ sâu ủy quyền và áp đặt giới hạn tối đa.

---

### 8.7 Đánh Đổi Thiết Kế

Cơ chế ủy quyền subagent mạnh mẽ nhưng đi kèm với chi phí đáng kể:

**Chi phí về độ phức tạp:**
Hệ thống đa agent khó gỡ lỗi hơn nhiều so với hệ thống đơn agent. Khi một tác vụ thất bại, việc xác định subagent nào gây ra lỗi và tại sao đòi hỏi công cụ quan sát chuyên biệt.

**Chi phí về token:**
Mỗi subagent có system prompt riêng, ngữ cảnh khởi đầu riêng, và vòng lặp riêng — tất cả đều tiêu thụ token. Ủy quyền song song có thể tiêu thụ nhiều gấp N lần so với thực hiện tuần tự, mặc dù thời gian thực hiện giảm.

**Chi phí về tính nhất quán:**
Các subagent hoạt động độc lập có thể đưa ra các quyết định xung đột nhau — ví dụ hai subagent cùng chỉnh sửa một tệp theo cách khác nhau. Điều phối để tránh xung đột là trách nhiệm của agent chính.

**Lợi ích bù đắp:**
Những chi phí này được bù đắp bởi khả năng xử lý các tác vụ vượt quá giới hạn của một cửa sổ ngữ cảnh đơn lẻ, khả năng song song hóa giảm thời gian thực hiện, và khả năng chuyên môn hóa ngữ cảnh tăng chất lượng kết quả.

---

### 8.8 Ví Dụ Xuyên Suốt

Với tác vụ ban đầu _"Sửa test thất bại trong `auth.test.ts`"_, ủy quyền subagent có thể không cần thiết — đây là tác vụ đủ nhỏ để xử lý trong một vòng lặp đơn. Nhưng nếu tác vụ mở rộng thành _"Sửa toàn bộ test suite đang thất bại và đảm bảo không có regression"_, agent chính có thể:

```
Agent chính: Phân tích danh sách test thất bại → xác định 3 nhóm độc lập

→ Subagent 1: Sửa 12 test trong nhóm xác thực (auth)
→ Subagent 2: Sửa 8 test trong nhóm phân quyền (authorization)
→ Subagent 3: Sửa 5 test trong nhóm session management

[Chạy song song — tiết kiệm ~60% thời gian]

Agent chính: Nhận tóm tắt từ 3 subagent
→ Chạy toàn bộ test suite để kiểm tra regression
→ Tổng hợp báo cáo kết quả
```

---

## 9. Lưu Trữ Phiên (Session Storage)

Phần cuối cùng trong kiến trúc cốt lõi của Claude Code là cơ chế lưu trữ phiên — cách hệ thống ghi lại, bảo tồn, và truy xuất lại những gì đã xảy ra trong một phiên làm việc. Đây là thành phần thường bị đánh giá thấp nhất nhưng lại đóng vai trò then chốt cho cả độ tin cậy lẫn khả năng kiểm tra của hệ thống.

---

### 9.1 Triết Lý Thiết Kế: Append-Only

Quyết định kiến trúc quan trọng nhất trong `history.ts` là chọn mô hình **append-only** (chỉ thêm vào) thay vì mô hình ghi đè. Điều này có nghĩa là:

- Mỗi hành động, tin nhắn, kết quả công cụ, và sự kiện đều được **thêm vào cuối** nhật ký
- Không có thao tác nào được **sửa đổi hoặc xóa** các mục đã ghi
- Lịch sử là **bất biến** — một khi đã ghi, nó tồn tại mãi mãi trong phiên đó

Triết lý này bắt nguồn từ cùng một nguyên tắc đã được chứng minh trong các hệ thống phân tán, cơ sở dữ liệu event-sourced, và hệ thống tài chính: **bản ghi bất biến là nền tảng của độ tin cậy có thể kiểm tra**.

---

### 9.2 Cấu Trúc Nhật Ký Phiên

Mỗi mục trong nhật ký phiên có cấu trúc nhất quán:

```typescript
{
  timestamp: number,          // Thời điểm sự kiện xảy ra (Unix ms)
  type: EventType,            // Loại sự kiện
  sessionId: string,          // ID phiên duy nhất
  turnId: string,             // ID lượt tương tác
  content: EventContent,      // Nội dung cụ thể của sự kiện
  metadata: EventMetadata     // Siêu dữ liệu bổ sung
}
```

**Các loại sự kiện (EventType) được ghi lại:**

| Loại sự kiện          | Nội dung được ghi                          |
| --------------------- | ------------------------------------------ |
| `USER_MESSAGE`        | Tin nhắn gốc từ người dùng                 |
| `ASSISTANT_MESSAGE`   | Phản hồi từ mô hình                        |
| `TOOL_CALL`           | Công cụ được gọi và tham số đầu vào        |
| `TOOL_RESULT`         | Kết quả trả về từ công cụ                  |
| `PERMISSION_REQUEST`  | Yêu cầu phân quyền và quyết định           |
| `PERMISSION_DECISION` | Người dùng chấp nhận hay từ chối           |
| `CONTEXT_COMPACT`     | Sự kiện nén ngữ cảnh và tóm tắt            |
| `SUBAGENT_DELEGATED`  | Ủy quyền cho subagent                      |
| `SUBAGENT_RESULT`     | Kết quả từ subagent                        |
| `SESSION_START`       | Khởi đầu phiên với siêu dữ liệu môi trường |
| `SESSION_END`         | Kết thúc phiên với tóm tắt tổng thể        |
| `ERROR`               | Lỗi xảy ra trong vòng lặp                  |
| `INTERRUPT`           | Người dùng ngắt vòng lặp                   |

---

### 9.3 Ba Chức Năng Cốt Lõi Của Session Storage

Nhật ký phiên phục vụ ba chức năng khác nhau nhưng liên kết chặt chẽ:

---

**Chức năng 1 — Tiếp Tục Phiên (Session Resumption)**

Khi một phiên làm việc bị gián đoạn — do mất kết nối, người dùng thoát ra, hoặc lỗi hệ thống — nhật ký append-only cho phép phiên được **tiếp tục từ điểm dừng** mà không mất tiến độ.

Quá trình tiếp tục phiên diễn ra như sau:

```
1. Đọc toàn bộ nhật ký phiên từ đĩa
2. Tái tạo lại trạng thái cuối cùng của vòng lặp agent
3. Xác định điểm dừng cuối cùng (tool call nào đang thực thi?)
4. Kiểm tra tính nhất quán (kết quả tool có khớp với yêu cầu không?)
5. Tiếp tục vòng lặp từ trạng thái đã tái tạo
```

Thiết kế này đặc biệt quan trọng cho các tác vụ dài — ví dụ refactor lớn có thể mất hàng giờ — nơi việc phải bắt đầu lại từ đầu do lỗi kết nối sẽ rất tốn kém.

---

**Chức năng 2 — Kiểm Tra và Gỡ Lỗi (Audit and Debugging)**

Nhật ký đầy đủ và bất biến tạo ra một **audit trail** hoàn chỉnh — hồ sơ chính xác về mọi thứ đã xảy ra trong phiên:

- Người dùng đã yêu cầu gì chính xác?
- Agent đã quyết định làm gì và theo trình tự nào?
- Công cụ nào đã được gọi với tham số gì?
- Kết quả nào đã được nhận về?
- Phân quyền nào đã được yêu cầu và được phê duyệt?
- Nén ngữ cảnh đã xảy ra ở điểm nào và giữ lại thông tin gì?

Điều này cực kỳ có giá trị khi một tác vụ tạo ra kết quả không mong đợi — thay vì phải đoán điều gì đã xảy ra, nhà phát triển có thể **phát lại chính xác toàn bộ chuỗi sự kiện**.

---

**Chức năng 3 — Nền Tảng Cho Phân Tích Ngoại Tuyến (Offline Analysis Foundation)**

Nhật ký phiên là nguyên liệu thô cho nhiều loại phân tích ngoại tuyến:

**Phân tích hiệu suất:** Công cụ nào mất nhiều thời gian nhất? Vòng lặp nào tốn nhiều token nhất? Những tác vụ loại nào thường yêu cầu nhiều vòng lặp sửa đổi?

**Phân tích hành vi:** Agent có xu hướng thử những cách tiếp cận nào trước? Nó có nhất quán trong cách xử lý các loại lỗi tương tự không?

**Phân tích an toàn:** Có tool call nào đáng ngờ không? Có mẫu hành vi nào gợi ý prompt injection không? Phân quyền nào thường xuyên bị từ chối?

**Cải thiện mô hình:** Anthropic có thể sử dụng dữ liệu phiên ẩn danh để xác định các trường hợp mà agent gặp khó khăn — và cải thiện các phiên bản mô hình tương lai.

---

### 9.4 Quản Lý Vòng Đời Phiên

`history.ts` không chỉ ghi nhật ký — nó còn quản lý toàn bộ vòng đời của phiên:

**Khởi tạo phiên:**
Khi một phiên mới bắt đầu, hệ thống tạo một ID phiên duy nhất (UUID), ghi sự kiện `SESSION_START` với siêu dữ liệu môi trường đầy đủ (phiên bản Claude Code, thư mục làm việc, chế độ phân quyền, cấu hình MCP), và thiết lập cấu trúc tệp nhật ký.

**Trong phiên:**
Mỗi sự kiện được ghi ngay lập tức khi xảy ra — không có buffering. Điều này đảm bảo rằng ngay cả khi hệ thống bị sập đột ngột, nhật ký vẫn nhất quán đến điểm ngay trước khi sự cố xảy ra.

**Kết thúc phiên:**
Sự kiện `SESSION_END` được ghi với:

- Tóm tắt tổng thể những gì đã được thực hiện
- Thống kê sử dụng (số token, số tool call, thời gian)
- Trạng thái cuối cùng (hoàn thành / thất bại / bị ngắt)
- Danh sách tệp đã được sửa đổi

**Lưu trữ dài hạn:**
Các phiên cũ không tự động bị xóa. Hệ thống duy trì một chỉ mục các phiên đã hoàn thành, cho phép người dùng tìm kiếm và xem lại lịch sử làm việc trước đây.

---

### 9.5 Mối Quan Hệ Với Ngữ Cảnh Agent

Có một sự phân biệt quan trọng cần hiểu rõ giữa **nhật ký phiên** và **ngữ cảnh agent**:

| Khía cạnh      | Nhật ký phiên (`history.ts`)           | Ngữ cảnh agent (`query.ts`)        |
| -------------- | -------------------------------------- | ---------------------------------- |
| **Mục đích**   | Bản ghi vĩnh viễn đầy đủ               | Bộ nhớ làm việc tức thời           |
| **Vị trí**     | Trên đĩa (persistent)                  | Trong bộ nhớ (RAM)                 |
| **Kích thước** | Không giới hạn                         | Bị giới hạn bởi cửa sổ ngữ cảnh    |
| **Nén**        | Không bao giờ bị nén                   | Được nén khi cần                   |
| **Truy cập**   | Đọc bởi con người và công cụ phân tích | Chỉ đọc bởi mô hình trong vòng lặp |
| **Bất biến**   | Hoàn toàn bất biến                     | Thay đổi mỗi vòng lặp              |

Khi pipeline nén ngữ cảnh trong `compact.ts` nén lịch sử để giải phóng không gian cửa sổ ngữ cảnh, **nhật ký phiên vẫn giữ nguyên toàn bộ thông tin gốc**. Đây là lưới an toàn quan trọng — nếu nén bỏ sót thông tin quan trọng, nhà phát triển vẫn có thể tra cứu nhật ký đầy đủ.

---

### 9.6 Đánh Đổi Thiết Kế

**Lợi ích của append-only:**

- **Đơn giản và đáng tin cậy:** Không có race condition khi ghi, không có nguy cơ dữ liệu bị hỏng do ghi đè
- **Khả năng phát lại đầy đủ:** Có thể tái tạo chính xác bất kỳ trạng thái nào trong lịch sử phiên
- **Audit trail hoàn chỉnh:** Không có khoảng trống trong hồ sơ — mọi thứ đều được ghi lại

**Chi phí của append-only:**

- **Dung lượng lưu trữ tăng dần:** Các phiên dài tạo ra nhật ký lớn. Nếu không có chính sách dọn dẹp, lưu trữ có thể tăng không kiểm soát
- **Tìm kiếm chậm hơn:** Tìm kiếm trong nhật ký lớn tốn nhiều thời gian hơn so với cơ sở dữ liệu có chỉ mục
- **Không có cơ chế sửa đổi:** Nếu người dùng muốn "quên" một phần lịch sử (ví dụ vì lý do bảo mật), append-only không hỗ trợ điều này một cách tự nhiên

---

### 9.7 Ví Dụ Xuyên Suốt — Toàn Bộ Nhật Ký

Với tác vụ _"Sửa test thất bại trong `auth.test.ts`"_, nhật ký phiên đầy đủ sẽ trông như sau:

```
[10:00:00] SESSION_START
  sessionId: "abc-123"
  workingDir: "/projects/myapp"
  mode: "default"

[10:00:01] USER_MESSAGE
  content: "Sửa test thất bại trong auth.test.ts"

[10:00:02] ASSISTANT_MESSAGE
  content: "Tôi sẽ đọc tệp test trước để hiểu lỗi..."

[10:00:02] TOOL_CALL
  tool: "FileReadTool"
  args: { path: "auth.test.ts" }

[10:00:02] TOOL_RESULT
  tool: "FileReadTool"
  result: "[nội dung tệp 200 dòng]"

[10:00:03] TOOL_CALL
  tool: "BashTool"
  command: "npm test auth.test.ts"

[10:00:03] PERMISSION_REQUEST
  tool: "BashTool"
  command: "npm test auth.test.ts"
  mode: "default"

[10:00:05] PERMISSION_DECISION
  decision: "approved"
  user: "always_allow_this_command"

[10:00:15] TOOL_RESULT
  tool: "BashTool"
  result: "3 tests failed: [chi tiết lỗi]"

[10:00:16] TOOL_CALL
  tool: "FileEditTool"
  args: { path: "auth.ts", old: "...", new: "..." }

[10:00:16] TOOL_RESULT
  tool: "FileEditTool"
  result: "success"

[10:00:17] TOOL_CALL
  tool: "BashTool"
  command: "npm test auth.test.ts"

[10:00:27] TOOL_RESULT
  tool: "BashTool"
  result: "All tests passed ✓"

[10:00:28] ASSISTANT_MESSAGE
  content: "Đã sửa thành công. Vấn đề là [giải thích]..."

[10:00:28] SESSION_END
  status: "completed"
  filesModified: ["auth.ts"]
  tokenUsed: 8420
  toolCalls: 5
  duration: "28 seconds"
```

Nhật ký này là bản ghi hoàn chỉnh và bất biến — nếu kết quả bất ngờ xảy ra sau đó, nhà phát triển có thể xem lại chính xác từng quyết định mà agent đã đưa ra.

---

## 10. Đối Chiếu Kiến Trúc Với OpenClaw

Cho đến nay, chúng ta đã phân tích Claude Code như một hệ thống độc lập. Phần này mở rộng góc nhìn bằng cách so sánh nó với OpenClaw — một hệ thống agent mã nguồn mở với bối cảnh triển khai hoàn toàn khác. Mục tiêu không phải là xác định hệ thống nào "tốt hơn", mà là cho thấy **cùng một câu hỏi thiết kế có thể cho ra những kiến trúc rất khác nhau khi ngữ cảnh triển khai thay đổi**.

---

### 10.1 Giới Thiệu OpenClaw

OpenClaw là một **gateway trợ lý cá nhân đa kênh** — một hệ thống agent được thiết kế để hoạt động như một điểm trung tâm kết nối nhiều kênh giao tiếp (Slack, Discord, email, SMS, v.v.) với nhiều mô hình AI và dịch vụ bên ngoài.

**Bối cảnh triển khai của OpenClaw:**

- **Người dùng:** Cá nhân hoặc nhóm nhỏ muốn tự lưu trữ (self-host) trợ lý AI
- **Môi trường:** Server riêng hoặc cloud, không phải CLI tương tác
- **Kênh:** Nhiều kênh đầu vào đồng thời (chat, email, API)
- **Mô hình sử dụng:** Chạy liên tục 24/7, phản hồi theo sự kiện
- **Quan hệ người dùng:** Người dùng là đồng thời là người triển khai và người vận hành

So với Claude Code — được thiết kế cho một nhà phát triển tương tác trực tiếp qua CLI trong một phiên làm việc có thời hạn — OpenClaw phải đối mặt với một tập hợp ràng buộc và yêu cầu hoàn toàn khác.

---

### 10.2 Sáu Chiều So Sánh

---

**Chiều 1 — Mô Hình An Toàn**

**Claude Code — Đánh giá từng hành động:**
Như đã phân tích trong Phần 4, Claude Code sử dụng hệ thống phân quyền bảy chế độ đánh giá từng tool call riêng lẻ. Bộ phân loại ML trong auto-mode quyết định theo ngữ cảnh cụ thể của từng hành động.

_Lý do:_ Claude Code hoạt động trên máy của nhà phát triển, nơi các hành động có thể ảnh hưởng trực tiếp đến mã nguồn, dữ liệu, và cơ sở hạ tầng thực. Mỗi lệnh shell có thể có hậu quả không thể đảo ngược — do đó cần đánh giá chi tiết ở cấp độ từng hành động.

**OpenClaw — Kiểm soát truy cập ở cấp perimeter:**
OpenClaw áp dụng mô hình an toàn khác: thay vì đánh giá từng hành động trong khi chạy, nó thiết lập **ranh giới tin tưởng ở cấp perimeter** — xác định trước những gì hệ thống được phép làm trong cấu hình triển khai, và trong phạm vi đó, agent hoạt động tự do không cần kiểm tra thêm.

_Lý do:_ OpenClaw chạy như một dịch vụ tự động không có người dùng tương tác theo thời gian thực. Không có ai để hỏi khi nhận được một tin nhắn Slack lúc 3 giờ sáng — hệ thống phải tự quyết định dựa trên cấu hình đã được thiết lập từ trước.

**Bài học thiết kế:**
Mô hình an toàn tối ưu phụ thuộc vào **liệu có con người trong vòng lặp hay không**. Khi có người dùng tương tác theo thời gian thực, đánh giá từng hành động cho phép kiểm soát chi tiết hơn. Khi hệ thống chạy tự động, kiểm soát ở cấp perimeter là thực tế duy nhất.

---

**Chiều 2 — Cấu Trúc Vòng Lặp**

**Claude Code — Vòng lặp CLI đơn lẻ:**
Claude Code có một vòng lặp chính duy nhất trong `query.ts` — vòng lặp `while-true` đồng bộ về mặt logic, xử lý một tác vụ từ đầu đến cuối trước khi kết thúc phiên.

_Lý do:_ Mô hình sử dụng CLI tự nhiên là tuần tự — người dùng gõ lệnh, chờ kết quả, rồi gõ lệnh tiếp theo. Vòng lặp đơn phản ánh đúng luồng tương tác này.

**OpenClaw — Runtime nhúng trong mặt phẳng điều khiển gateway:**
OpenClaw không có vòng lặp CLI đơn lẻ. Thay vào đó, logic agent được nhúng như một **thành phần trong mặt phẳng điều khiển của gateway** — một kiến trúc hướng sự kiện nơi nhiều luồng xử lý có thể chạy đồng thời, mỗi luồng phản hồi một sự kiện đầu vào từ một kênh khác nhau.

_Lý do:_ Gateway phải xử lý đồng thời nhiều người dùng gửi tin nhắn từ nhiều kênh. Kiến trúc hướng sự kiện là tự nhiên cho loại hệ thống này.

**Bài học thiết kế:**
Cấu trúc vòng lặp phản ánh **mô hình tương tác cơ bản** của hệ thống. Tương tác tuần tự một người dùng → vòng lặp đơn. Tương tác đồng thời nhiều người dùng → kiến trúc hướng sự kiện.

---

**Chiều 3 — Quản Lý Ngữ Cảnh**

**Claude Code — Mở rộng cửa sổ ngữ cảnh:**
Claude Code quản lý ngữ cảnh trong phạm vi một cửa sổ ngữ cảnh duy nhất, mở rộng nó bằng pipeline nén năm tầng khi cần. Ngữ cảnh là **cục bộ với một phiên làm việc**.

**OpenClaw — Đăng ký năng lực toàn gateway:**
OpenClaw tiếp cận quản lý ngữ cảnh ở cấp độ khác: thay vì mở rộng cửa sổ ngữ cảnh của một phiên, nó xây dựng một **kho lưu trữ năng lực toàn gateway** — một cơ sở dữ liệu trung tâm lưu trữ thông tin về người dùng, lịch sử tương tác, và ngữ cảnh liên quan, có thể được truy vấn theo yêu cầu khi xử lý bất kỳ sự kiện nào.

_Lý do:_ Vì OpenClaw phục vụ cùng một người dùng qua nhiều kênh và nhiều phiên trong thời gian dài, nó cần một cơ chế bộ nhớ xuyên phiên — điều mà cửa sổ ngữ cảnh đơn lẻ không thể cung cấp.

**Bài học thiết kế:**
Quản lý ngữ cảnh phải phù hợp với **chân trời thời gian** của hệ thống. Tác vụ ngắn hạn → cửa sổ ngữ cảnh. Quan hệ dài hạn với người dùng → kho lưu trữ ngữ cảnh xuyên phiên.

---

**Chiều 4 — Cơ Chế Mở Rộng**

**Claude Code — Bốn cơ chế phân tầng:**
Như đã phân tích trong Phần 7, Claude Code cung cấp MCP, plugins, skills, và hooks — bốn cơ chế với các mức độ tin tưởng và phạm vi khác nhau, tất cả hoạt động trong phân cấp phân quyền.

**OpenClaw — Đăng ký năng lực ở cấp gateway:**
OpenClaw sử dụng một mô hình mở rộng khác: tất cả năng lực — bao gồm công cụ, kênh giao tiếp, và tích hợp bên ngoài — được **đăng ký vào một registry trung tâm** ở cấp gateway. Khi một agent cần sử dụng một năng lực, nó truy vấn registry thay vì gọi trực tiếp.

_Lý do:_ Trong kiến trúc gateway đa kênh, cần có một điểm trung tâm quản lý tất cả năng lực để các kênh khác nhau có thể chia sẻ và tái sử dụng chúng nhất quán.

**Bài học thiết kế:**
Mô hình mở rộng phụ thuộc vào **cấu trúc triển khai**. Triển khai đơn người dùng → cơ chế mở rộng cục bộ linh hoạt. Triển khai đa kênh → registry trung tâm để chia sẻ năng lực.

---

**Chiều 5 — Mô Hình Phân Quyền Người Dùng**

**Claude Code — Phân cấp principal ba tầng:**
Anthropic → Operator → User. Mỗi tầng có phạm vi quyền hạn được xác định rõ ràng.

**OpenClaw — Người dùng là operator:**
Vì OpenClaw được tự lưu trữ bởi cá nhân hoặc nhóm nhỏ, ranh giới giữa "operator" và "user" thường biến mất. Người triển khai hệ thống thường cũng là người sử dụng chính — do đó OpenClaw sử dụng mô hình phân quyền đơn giản hơn nơi người dùng tin tưởng có thể cấu hình hầu hết mọi khía cạnh của hệ thống.

**Bài học thiết kế:**
Độ phức tạp của mô hình phân quyền phải tỷ lệ với **sự đa dạng của người dùng**. Nền tảng thương mại với hàng triệu người dùng không đồng nhất → phân cấp phức tạp. Công cụ tự lưu trữ cho người dùng đồng nhất → mô hình đơn giản hơn.

---

**Chiều 6 — Lưu Trữ Trạng Thái**

**Claude Code — Append-only trong phạm vi phiên:**
Như đã phân tích trong Phần 9, Claude Code lưu trữ nhật ký bất biến cho từng phiên nhưng không có cơ chế bộ nhớ xuyên phiên tích hợp sẵn.

**OpenClaw — Lưu trữ trạng thái dai dẳng xuyên phiên:**
OpenClaw duy trì cơ sở dữ liệu trạng thái dai dẳng — lưu trữ hồ sơ người dùng, lịch sử tương tác, và ngữ cảnh liên quan qua nhiều phiên và nhiều kênh. Agent có thể truy vấn lịch sử của bất kỳ người dùng nào trước khi phản hồi.

_Lý do:_ Trợ lý cá nhân có giá trị lớn hơn khi nó "nhớ" người dùng — sở thích, lịch sử yêu cầu, và ngữ cảnh cá nhân. Điều này đòi hỏi lưu trữ xuyên phiên, không chỉ trong phiên.

**Bài học thiết kế:**
Yêu cầu bộ nhớ phụ thuộc vào **chân trời quan hệ** với người dùng. Tác vụ kỹ thuật ngắn hạn → bộ nhớ trong phiên là đủ. Trợ lý cá nhân dài hạn → bộ nhớ xuyên phiên là thiết yếu.

---

### 10.3 Bảng Tổng Hợp Sáu Chiều So Sánh

| Chiều so sánh             | Claude Code             | OpenClaw                       | Yếu tố quyết định                          |
| ------------------------- | ----------------------- | ------------------------------ | ------------------------------------------ |
| **Mô hình an toàn**       | Đánh giá từng hành động | Kiểm soát ở cấp perimeter      | Có người dùng trong vòng lặp không?        |
| **Cấu trúc vòng lặp**     | CLI đơn lẻ              | Runtime nhúng trong gateway    | Mô hình tương tác: tuần tự hay đồng thời?  |
| **Quản lý ngữ cảnh**      | Mở rộng cửa sổ ngữ cảnh | Registry năng lực toàn gateway | Chân trời thời gian: ngắn hạn hay dài hạn? |
| **Cơ chế mở rộng**        | Bốn cơ chế phân tầng    | Registry năng lực trung tâm    | Cấu trúc triển khai: đơn hay đa kênh?      |
| **Phân quyền người dùng** | Ba tầng principal       | Người dùng là operator         | Sự đa dạng người dùng: cao hay thấp?       |
| **Lưu trữ trạng thái**    | Append-only trong phiên | Dai dẳng xuyên phiên           | Chân trời quan hệ: ngắn hay dài?           |

---

### 10.4 Bài Học Tổng Quát

Sự so sánh này tiết lộ một nguyên tắc quan trọng: **không có kiến trúc agent "đúng" mang tính phổ quát**. Các quyết định kiến trúc tốt nhất phụ thuộc vào:

**Ngữ cảnh triển khai:** CLI tương tác hay dịch vụ tự động? Một người dùng hay nhiều người dùng đồng thời? Tương tác ngắn hạn hay quan hệ dài hạn?

**Mục tiêu sản phẩm:** Tăng năng suất nhà phát triển hay cung cấp trợ lý cá nhân? Tác vụ kỹ thuật hay tương tác đa kênh?

**Giả định về người dùng:** Người dùng có kỹ thuật và biết cách cấu hình không? Họ có tương tác theo thời gian thực không? Họ cần bao nhiêu quyền kiểm soát?

**Yêu cầu an toàn:** Hậu quả của hành động sai là gì? Môi trường có được kiểm soát không? Ai chịu trách nhiệm nếu có sự cố?

Hiểu rõ những yếu tố này là bước đầu tiên để đưa ra các quyết định kiến trúc có căn cứ — thay vì sao chép mù quáng kiến trúc của hệ thống khác vào một bối cảnh không phù hợp.

---

## 11. Thảo Luận

Phần này tổng hợp các quan sát xuyên suốt toàn bộ phân tích, rút ra những nhận xét rộng hơn về ý nghĩa của các lựa chọn thiết kế của Claude Code, và đặt chúng trong bối cảnh các xu hướng phát triển rộng hơn của hệ thống agent AI.

---

### 11.1 Token Là Ràng Buộc Cắt Ngang Thống Nhất

Một trong những quan sát nổi bật nhất từ phân tích này là cách **kinh tế token** hoạt động như một ràng buộc cắt ngang ảnh hưởng đồng thời đến tất cả năm giá trị thiết kế:

**Ảnh hưởng đến Quyền Quyết Định của Con Người:** Mô tả phân quyền dài hơn trong system prompt giúp người dùng hiểu rõ hơn — nhưng tốn token. Hệ thống phải cân bằng giữa minh bạch và hiệu quả.

**Ảnh hưởng đến An Toàn:** Kiểm tra an toàn chi tiết hơn đòi hỏi nhiều ngữ cảnh hơn trong cửa sổ — nhưng ngữ cảnh an toàn cạnh tranh với ngữ cảnh tác vụ.

**Ảnh hưởng đến Thực Thi Đáng Tin Cậy:** Giữ lại nhiều lịch sử hơn giúp agent nhất quán hơn — nhưng tốn nhiều token hơn và nhanh chóng đầy cửa sổ ngữ cảnh.

**Ảnh hưởng đến Khuếch Đại Năng Lực:** Mô tả công cụ phong phú hơn giúp mô hình sử dụng công cụ tốt hơn — nhưng mỗi công cụ bổ sung thêm vào system prompt.

**Ảnh hưởng đến Thích Ứng Ngữ Cảnh:** Cấu hình CLAUDE.md chi tiết hơn giúp agent thích nghi tốt hơn với dự án cụ thể — nhưng chiếm không gian ngữ cảnh quý giá.

Không có quyết định kiến trúc nào trong Claude Code tồn tại trong chân không — tất cả đều được thực hiện dưới áp lực chung của giới hạn token. Điều này tạo ra một hệ thống nơi mọi thứ đều đánh đổi với mọi thứ khác, và việc tối ưu hóa cục bộ một thành phần đôi khi làm suy yếu thành phần khác.

---

### 11.2 Sự Đơn Giản Của Vòng Lặp Cốt Lõi Là Có Chủ Ý

Một quan sát đáng ngạc nhiên: **vòng lặp agent cốt lõi cực kỳ đơn giản**. Về cơ bản, nó là:

```
while(true) { gọi_model() → chạy_tool() → lặp_lại() }
```

Có thể tưởng tượng một hệ thống phức tạp hơn nhiều — với lập kế hoạch rõ ràng, cơ chế phản ánh, đánh giá trung gian, và phân phối công việc thông minh. Nhưng Claude Code chọn để **tất cả độ phức tạp này nằm trong mô hình**, không phải trong harness.

Đây là một bet lớn: đặt cược rằng khả năng lý luận của mô hình ngôn ngữ đủ mạnh để lập kế hoạch, điều chỉnh, và tự phục hồi — và rằng harness phức tạp hơn sẽ cản trở nhiều hơn hỗ trợ. Dữ liệu thực nghiệm cho đến nay ủng hộ bet này: khảo sát nội bộ của Anthropic cho thấy 27% tác vụ là những việc không thể làm được không có công cụ — không phải vì harness thông minh mà vì khả năng lý luận của mô hình.

Tuy nhiên điều này cũng tạo ra một điểm yếu: **hệ thống chỉ tốt bằng khả năng lý luận của mô hình**. Khi mô hình mắc lỗi lý luận — diễn giải sai yêu cầu, bỏ sót trường hợp biên, hoặc đi vào vòng lặp sửa lỗi vô nghĩa — harness không có cơ chế phục hồi thông minh nào ngoài việc chờ mô hình tự sửa.

---

### 11.3 Căng Thẳng Giữa Tự Chủ Và Kiểm Soát Chưa Được Giải Quyết Hoàn Toàn

Anthropic nêu rõ căng thẳng trung tâm: agent cần tự chủ để có giá trị, nhưng con người cần kiểm soát để tin tưởng. Claude Code giải quyết căng thẳng này qua hệ thống phân quyền bảy chế độ — nhưng giải pháp này có giới hạn quan trọng:

**Giới hạn 1 — Phụ thuộc vào cấu hình người dùng:**
Hệ thống chỉ an toàn như cách người dùng cấu hình nó. Người dùng chọn `bypassPermissions` trong môi trường sản xuất thực sự có thể gây ra thiệt hại nghiêm trọng — và hệ thống không thể ngăn chặn điều này nếu người dùng có thẩm quyền cấu hình.

**Giới hạn 2 — Bộ phân loại ML không hoàn hảo:**
Bộ phân loại trong auto-mode có thể mắc lỗi trong các trường hợp biên chưa từng thấy trong dữ liệu huấn luyện. Và bởi vì nó là hộp đen ML, rất khó để hiểu tại sao nó cho phép hoặc từ chối một hành động cụ thể.

**Giới hạn 3 — Hiện tượng quen thuộc với phê duyệt:**
Mặc dù Claude Code giảm số lượng lời nhắc phân quyền bằng cách xác định ranh giới thay vì hỏi từng hành động — vẫn có nguy cơ người dùng phê duyệt tự động các yêu cầu mà không đọc kỹ, đặc biệt trong các phiên làm việc dài.

---

### 11.4 Tính Mô Đun Là Sức Mạnh Và Điểm Yếu

Kiến trúc mô đun của Claude Code — với bảy thành phần rõ ràng và bốn cơ chế mở rộng riêng biệt — tạo ra **sức mạnh về tính linh hoạt**: mỗi thành phần có thể được cải thiện độc lập, và người dùng có thể mở rộng hệ thống mà không cần sửa đổi lõi.

Nhưng tính mô đun cũng tạo ra **điểm yếu về tính nhất quán**: khi nhiều thành phần tương tác, hành vi nổi lên ở ranh giới giữa các thành phần đôi khi khó dự đoán. Ví dụ, cách một MCP server tương tác với hệ thống phân quyền khi ngữ cảnh đang được nén có thể tạo ra hành vi bất ngờ không được kiểm tra rõ ràng trong bất kỳ thành phần đơn lẻ nào.

---

### 11.5 Phân Tích Tĩnh Có Giới Hạn

Một điểm quan trọng cần thừa nhận: **phân tích mã nguồn tĩnh tiết lộ cấu trúc nhưng không tiết lộ hành vi**. Chúng ta có thể thấy rằng bộ phân loại ML tồn tại — nhưng không thể biết nó hoạt động tốt như thế nào trong thực tế. Chúng ta có thể thấy rằng pipeline nén năm tầng được triển khai — nhưng không thể đo lường lượng thông tin bị mất trong mỗi lần nén.

Khoảng cách giữa kiến trúc được triển khai và hành vi quan sát được trong sản xuất là một trong những thách thức cơ bản nhất trong đánh giá hệ thống agent — và là chủ đề của Phần 12.

---

## 12. Các Hướng Mở Cho Hệ Thống Agent Tương Lai

Dựa trên phân tích kiến trúc Claude Code và sự đối chiếu với OpenClaw, phần này xác định sáu hướng mở — những vấn đề chưa được giải quyết thỏa đáng bởi các hệ thống hiện tại và hứa hẹn là lĩnh vực nghiên cứu và phát triển quan trọng.

---

### 12.1 Hướng Mở 1 — Khoảng Cách Quan Sát-Đánh Giá

**Vấn đề:**
Hệ thống agent hiện tại tạo ra rất nhiều dữ liệu quan sát — nhật ký phiên, tool call, kết quả thực thi — nhưng thiếu các phương pháp đánh giá tự động để biến dữ liệu thô này thành hiểu biết có thể hành động được.

Ví dụ, từ nhật ký phiên của Claude Code, chúng ta có thể thấy rằng agent đã thực hiện 47 tool call trong một tác vụ. Nhưng chúng ta không thể dễ dàng trả lời: Bao nhiêu trong số đó là cần thiết? Agent có đi theo đường dẫn hiệu quả nhất không? Nó có mắc các lỗi lý luận có thể phát hiện được không?

**Hướng nghiên cứu:**
Cần phát triển các **framework đánh giá tự động** có thể phân tích nhật ký phiên để xác định: hiệu quả của chuỗi tool call, độ nhất quán giữa các phiên tương tự, dấu hiệu sớm của các mẫu lỗi lặp đi lặp lại, và khoảng cách giữa hành vi quan sát được và hành vi mong đợi.

Tài liệu thực nghiệm gần đây cho thấy rằng agent thường "tự tin ca ngợi công việc của mình" ngay cả khi chất lượng thấp — điều này nhấn mạnh nhu cầu về đánh giá độc lập với quá trình tạo ra.

---

### 12.2 Hướng Mở 2 — Lưu Trữ và Truy Xuất Xuyên Phiên

**Vấn đề:**
Claude Code lưu trữ nhật ký phiên đầy đủ nhưng không có cơ chế tích hợp để **học từ các phiên trước** — mỗi phiên mới bắt đầu gần như từ đầu. Điều này có nghĩa là agent có thể lặp lại cùng một lỗi trong phiên mới mà nó đã học cách tránh trong phiên cũ.

**Hướng nghiên cứu:**
Cần phát triển các cơ chế **bộ nhớ xuyên phiên** cho phép agent:

- Ghi nhớ các giải pháp đã hoạt động cho các loại vấn đề cụ thể
- Nhớ các ràng buộc và sở thích của người dùng qua các phiên
- Xây dựng mô hình về codebase theo thời gian thay vì tái khám phá nó mỗi lần
- Nhận biết và tránh các mẫu lỗi đã gặp trước đó

Thách thức kỹ thuật bao gồm: cách chọn lọc thông tin nào đáng lưu giữ, cách biểu diễn kiến thức để truy xuất hiệu quả, và cách tránh bộ nhớ xuyên phiên trở thành nguồn thiên kiến hoặc lỗi cố định.

---

### 12.3 Hướng Mở 3 — Tiến Hóa Của Ranh Giới Harness

**Vấn đề:**
Claude Code đặt cược rằng mọi lý luận phức tạp nên nằm trong mô hình, không phải harness. Nhưng ranh giới tối ưu giữa "những gì mô hình làm" và "những gì harness làm" vẫn chưa được xác định rõ ràng về mặt lý thuyết và thực nghiệm.

Có những tác vụ mà harness thông minh hơn rõ ràng có lợi — ví dụ phát hiện vòng lặp vô tận, kiểm tra tính nhất quán giữa các tool call, hoặc ước tính chi phí trước khi thực thi. Nhưng harness phức tạp hơn cũng tạo ra độ khó bảo trì cao hơn và có thể can thiệp vào lý luận của mô hình theo những cách không mong muốn.

**Hướng nghiên cứu:**
Cần nghiên cứu thực nghiệm về **điểm tối ưu của ranh giới harness-mô hình** cho các loại tác vụ khác nhau. Đây bao gồm: khi nào harness nên can thiệp vào vòng lặp, loại kiểm tra nào nên được thực hiện bởi harness so với mô hình, và cách thiết kế harness có thể thích nghi với các điểm yếu cụ thể của mô hình mà không làm giảm điểm mạnh của nó.

---

### 12.4 Hướng Mở 4 — Mở Rộng Theo Chiều Sâu (Horizon Scaling)

**Vấn đề:**
Các cơ chế hiện tại — nén ngữ cảnh và ủy quyền subagent — cho phép Claude Code xử lý các tác vụ dài hơn giới hạn cửa sổ ngữ cảnh đơn lẻ. Nhưng vẫn có giới hạn thực tế về độ phức tạp của tác vụ có thể được xử lý đáng tin cậy.

Các tác vụ thực sự dài hạn — ví dụ "phát triển và duy trì một tính năng lớn qua nhiều tuần với nhiều vòng phản hồi" — vẫn vượt quá khả năng của các hệ thống hiện tại về tính nhất quán và độ tin cậy.

**Hướng nghiên cứu:**
Cần phát triển các kiến trúc **mở rộng theo chiều sâu thời gian** cho phép agent duy trì tính nhất quán và mục tiêu qua:

- Nhiều phiên làm việc kéo dài hàng ngày hoặc hàng tuần
- Thay đổi nhóm con người liên quan (handoff giữa các thành viên nhóm)
- Thay đổi trong codebase và yêu cầu theo thời gian
- Gián đoạn và tiếp tục không thể đoán trước

---

### 12.5 Hướng Mở 5 — Quản Trị Hệ Thống Agent

**Vấn đề:**
Khi các hệ thống agent trở nên mạnh hơn và được triển khai rộng rãi hơn trong môi trường tổ chức, các câu hỏi quản trị trở nên cấp bách hơn:

- Ai chịu trách nhiệm khi agent gây ra thiệt hại?
- Làm thế nào để kiểm tra agent trước khi triển khai trong môi trường nhạy cảm?
- Làm thế nào để đảm bảo tính nhất quán của hành vi agent qua các phiên bản cập nhật?
- Làm thế nào để audit hành vi agent trong môi trường được quy định chặt chẽ?

Claude Code có hệ thống phân cấp principal và nhật ký phiên đầy đủ — nhưng đây chỉ là nền tảng, không phải giải pháp hoàn chỉnh cho quản trị.

**Hướng nghiên cứu:**
Cần phát triển **framework quản trị** cho hệ thống agent bao gồm: tiêu chuẩn kiểm tra và chứng nhận, cơ chế giải thích trách nhiệm rõ ràng, giao thức kiểm tra tuân thủ tự động, và các hướng dẫn chính sách cho việc triển khai trong các ngành được quy định (y tế, tài chính, pháp lý).

---

### 12.6 Hướng Mở 6 — Góc Nhìn Đánh Giá Dài Hạn

**Vấn đề:**
Hầu hết các đánh giá hệ thống agent hiện tại tập trung vào **hiệu suất tác vụ ngắn hạn** — liệu agent có hoàn thành tác vụ cụ thể không, trong bao lâu, với bao nhiêu lỗi. Nhưng các tác động dài hạn của việc sử dụng agent rộng rãi chưa được đánh giá đầy đủ.

Ví dụ quan trọng từ dữ liệu của Anthropic: 27% tác vụ là những việc mà không có công cụ sẽ không được thử. Đây là tín hiệu tích cực — nhưng cũng đặt ra câu hỏi: loại tác vụ nào đang được thử mà trước đây không được? Liệu một số trong số đó có phải là những tác vụ mà tốt hơn là không nên thử không?

Ngoài ra có câu hỏi về **bảo tồn năng lực con người**: khi nhà phát triển ngày càng ủy quyền nhiều hơn cho agent, họ có mất dần một số kỹ năng quan trọng không? Và nếu có, điều đó có phải là vấn đề không?

**Hướng nghiên cứu:**
Cần phát triển các **phương pháp đánh giá dài hạn** đo lường: tác động của agent đối với năng lực và kỹ năng của nhà phát triển theo thời gian, chất lượng mã nguồn được tạo ra bởi agent so với con người theo nhiều chiều không chỉ là "đúng về mặt chức năng", tác động đến văn hóa nhóm và quy trình làm việc cộng tác, và các hiệu ứng bậc hai không lường trước từ việc triển khai agent rộng rãi.

---

### 12.7 Mối Liên Kết Giữa Sáu Hướng

Sáu hướng mở này không độc lập với nhau — chúng liên kết theo những cách quan trọng:

Khoảng cách quan sát-đánh giá (Hướng 1) là điều kiện tiên quyết để cải thiện bất kỳ hướng nào khác — nếu chúng ta không thể đo lường hành vi agent một cách đáng tin cậy, chúng ta không thể cải thiện nó một cách có hệ thống.

Lưu trữ xuyên phiên (Hướng 2) và mở rộng theo chiều sâu (Hướng 4) là hai mặt của cùng một vấn đề: làm thế nào để duy trì tính nhất quán và học hỏi qua thời gian.

Tiến hóa ranh giới harness (Hướng 3) và quản trị (Hướng 5) đều liên quan đến câu hỏi về trách nhiệm: khi nào harness chịu trách nhiệm về kết quả, và ai chịu trách nhiệm khi cả harness lẫn mô hình cùng đưa ra quyết định sai?

Góc nhìn đánh giá dài hạn (Hướng 6) là khung bao quát tất cả các hướng khác — nhắc nhở rằng tối ưu hóa hiệu suất ngắn hạn có thể không phù hợp với các mục tiêu dài hạn quan trọng hơn.

---

## 13. Công Trình Liên Quan (Related Work)

Nghiên cứu này đặt trong bối cảnh ba luồng tài liệu chính: hệ thống lập trình agentic, kiến trúc agent AI, và đánh giá an toàn agent.

---

### 13.1 Hệ Thống Lập Trình Agentic

**Thế hệ đầu tiên — Công cụ tự động hoàn thành:**
GitHub Copilot (2021) đánh dấu bước chuyển đầu tiên từ tìm kiếm mã sang gợi ý mã ngữ cảnh. Các công cụ này hoạt động ở cấp độ hoàn thành dòng hoặc hàm — không có khả năng thực thi hay lập kế hoạch đa bước.

**Thế hệ thứ hai — Trợ lý tích hợp IDE:**
Cursor, GitHub Copilot Chat, và các công cụ tương tự mở rộng sang tương tác ngôn ngữ tự nhiên trong IDE. Chúng có thể giải thích mã, gợi ý sửa đổi, và trả lời câu hỏi — nhưng vẫn chủ yếu là công cụ gợi ý, không phải agent tự chủ.

**Thế hệ thứ ba — Agent tự chủ:**
SWE-agent, Devin, và Claude Code đại diện cho thế hệ hiện tại: hệ thống có thể lập kế hoạch, thực thi, và lặp lại tự chủ. Nghiên cứu SWE-bench của Jimenez và cộng sự (2024) cung cấp benchmark chuẩn cho thế hệ này — đánh giá khả năng giải quyết các vấn đề GitHub thực tế từ đầu đến cuối.

**So sánh với Claude Code:**
SWE-agent sử dụng giao diện agent-computer (ACI) được tối ưu hóa đặc biệt cho các tác vụ kỹ thuật phần mềm. Devin nhấn mạnh vào trải nghiệm người dùng và khả năng cộng tác. Claude Code phân biệt bằng cách tập trung vào **tích hợp sâu với môi trường nhà phát triển hiện có** và hệ thống phân quyền linh hoạt cho phép triển khai từ tương tác đến hoàn toàn tự chủ.

---

### 13.2 Kiến Trúc Agent AI Tổng Quát

**ReAct và các biến thể:**
Yao và cộng sự (2022) giới thiệu framework ReAct — kết hợp lý luận (Reasoning) và hành động (Acting) trong một vòng lặp thống nhất. Claude Code's agent loop về cơ bản là triển khai sản xuất của kiến trúc ReAct, được mở rộng với các hệ thống con cho an toàn, ngữ cảnh, và ủy quyền.

**Chain-of-Thought và Tree-of-Thought:**
Wei và cộng sự (2022) cho thấy rằng nhắc nhở mô hình "suy nghĩ từng bước" cải thiện đáng kể hiệu suất trên các tác vụ phức tạp. Yao và cộng sự (2023) mở rộng điều này thành Tree-of-Thought, cho phép khám phá nhiều đường dẫn lý luận song song. Claude Code không triển khai Tree-of-Thought trực tiếp trong harness — thay vào đó dựa vào khả năng lý luận nội tại của mô hình, với ủy quyền subagent như một cơ chế song song hóa ở cấp cao hơn.

**Hệ thống đa agent:**
AutoGen (Wu và cộng sự, 2023), LangGraph, và CrewAI đại diện cho xu hướng xây dựng hệ thống với nhiều agent chuyên biệt tương tác. Claude Code hỗ trợ đa agent thông qua cơ chế ủy quyền subagent, nhưng thiết kế hướng đến **ủy quyền có mục đích** (mỗi subagent được tạo ra cho một tác vụ cụ thể) hơn là **mạng lưới agent liên tục** (các agent chuyên biệt tồn tại liên tục và giao tiếp qua tin nhắn).

**Memory-Augmented Agents:**
MemGPT (Packer và cộng sự, 2023) đề xuất kiến trúc phân cấp bộ nhớ — với bộ nhớ ngữ cảnh nhanh và bộ nhớ ngoài chậm — để vượt qua giới hạn cửa sổ ngữ cảnh. Pipeline nén ngữ cảnh của Claude Code giải quyết vấn đề tương tự nhưng theo cách khác: thay vì duy trì bộ nhớ ngoài rõ ràng, nó nén bộ nhớ nội tại. Đây là đánh đổi giữa **độ trong suốt** (MemGPT cho phép kiểm tra rõ ràng những gì được nhớ) và **tính đơn giản của triển khai** (nén nội tại không yêu cầu cơ sở hạ tầng lưu trữ bổ sung).

---

### 13.3 An Toàn và Căn Chỉnh Agent

**Tấn công Prompt Injection:**
Perez và Ribeiro (2022) và các nghiên cứu tiếp theo đã làm rõ mối đe dọa của prompt injection trong hệ thống agent — nơi đầu vào độc hại từ môi trường (tệp, trang web, kết quả API) cố gắng thay đổi hành vi của agent. Hệ thống phân quyền của Claude Code, đặc biệt là bộ phân loại ML trong auto-mode, được thiết kế một phần để giảm thiểu rủi ro này.

**Nguyên Tắc Đặc Quyền Tối Thiểu cho Agent:**
Shafran và cộng sự (2024) đề xuất áp dụng nguyên tắc đặc quyền tối thiểu vào thiết kế hệ thống agent — chỉ cấp cho agent quyền tối thiểu cần thiết cho tác vụ cụ thể. Claude Code phản ánh nguyên tắc này qua tính khả dụng có điều kiện của công cụ và hệ thống phân quyền bảy chế độ.

**Đánh Giá An Toàn Agent:**
Tài liệu ngày càng nhiều về benchmark an toàn cho agent — AgentBench, τ-bench, và các framework đánh giá khác — phản ánh sự nhận thức ngày càng tăng rằng đánh giá hiệu suất tác vụ đơn thuần là không đủ. Các benchmark này đánh giá: liệu agent có làm những gì được yêu cầu không, liệu nó có làm những gì không được yêu cầu không, và liệu nó có thể bị thao túng để làm những điều có hại không.

**Khung An Toàn Agent của Anthropic:**
Hướng dẫn triển khai agent an toàn của Anthropic (2024) trực tiếp thông báo nhiều quyết định kiến trúc của Claude Code — đặc biệt là hệ thống phân cấp principal, thiết kế hệ thống phân quyền, và các chiến lược giảm thiểu prompt injection. Phân tích này cung cấp bằng chứng mã nguồn về cách các nguyên tắc đó được triển khai cụ thể.

---

### 13.4 Model Context Protocol

MCP (Anthropic, 2024) là một đóng góp kiến trúc quan trọng vượt ra ngoài Claude Code — nó giải quyết vấn đề tích hợp N×M ảnh hưởng đến toàn bộ hệ sinh thái AI. Bằng cách tạo ra một giao thức chuẩn cho việc kết nối mô hình AI với công cụ và nguồn dữ liệu, MCP thực hiện cho AI những gì LSP đã thực hiện cho IDE: **giảm chi phí tích hợp từ O(N×M) xuống O(N+M)**.

Các nghiên cứu gần đây về khả năng tương tác công cụ AI (Schick và cộng sự, 2023; Qin và cộng sự, 2023) đã chỉ ra tầm quan trọng của việc chuẩn hóa giao diện công cụ — MCP đại diện cho triển khai sản xuất quan trọng nhất của hướng nghiên cứu này cho đến nay.

---

## 14. Kết Luận

Nghiên cứu này đã phân tích Claude Code như một hệ thống sản xuất đại diện cho thế hệ hiện tại của coding agent tự chủ. Bằng cách kết hợp phân tích mã nguồn ở cấp độ tệp với so sánh kiến trúc và đặt trong bối cảnh tài liệu rộng hơn, chúng ta đã xây dựng một bức tranh toàn diện về không gian thiết kế mà các hệ thống như Claude Code phải điều hướng.

---

### 14.1 Những Gì Chúng Ta Đã Học

**Về kiến trúc Claude Code:**

Vòng lặp cốt lõi đơn giản đến bất ngờ — `while(true) { gọi_model() → chạy_tool() → lặp_lại() }` — nhưng được bao quanh bởi năm hệ thống con phức tạp: phân quyền bảy chế độ với bộ phân loại ML, pipeline nén ngữ cảnh năm tầng, bốn cơ chế mở rộng phân tầng, ủy quyền subagent với 21 tham số vòng đời, và lưu trữ phiên append-only.

Tất cả các quyết định kiến trúc này bắt nguồn từ năm giá trị con người — quyền quyết định, an toàn, thực thi đáng tin cậy, khuếch đại năng lực, và thích ứng ngữ cảnh — và được thực hiện dưới ràng buộc cắt ngang của kinh tế token.

**Về không gian thiết kế rộng hơn:**

So sánh với OpenClaw cho thấy rằng câu trả lời cho cùng một câu hỏi thiết kế có thể rất khác nhau khi bối cảnh triển khai thay đổi. Không có kiến trúc "đúng" mang tính phổ quát — chỉ có các kiến trúc phù hợp hoặc không phù hợp với bối cảnh cụ thể.

**Về các vấn đề chưa được giải quyết:**

Sáu hướng mở — khoảng cách quan sát-đánh giá, lưu trữ xuyên phiên, tiến hóa ranh giới harness, mở rộng theo chiều sâu, quản trị, và góc nhìn đánh giá dài hạn — đại diện cho những thách thức cơ bản nhất mà lĩnh vực cần giải quyết để đưa hệ thống agent từ công cụ hữu ích trong phòng thí nghiệm trở thành cơ sở hạ tầng đáng tin cậy trong sản xuất.

---

### 14.2 Đóng Góp Của Nghiên Cứu Này

Nghiên cứu này đóng góp ba thứ cho cộng đồng:

**Thứ nhất — Mô tả kiến trúc có căn cứ mã nguồn:**
Thay vì suy luận từ tài liệu sản phẩm hoặc hành vi quan sát được, chúng ta đã truy xuất từng quyết định kiến trúc đến các tệp và hàm cụ thể trong codebase. Điều này tạo ra mức độ tin cậy cao hơn so với phân tích dựa trên tài liệu công khai.

**Thứ hai — Framework phân tích không gian thiết kế:**
Bảy câu hỏi thiết kế lặp đi lặp lại — lý luận nằm ở đâu, vòng lặp được cấu trúc ra sao, chính sách an toàn nào, bề mặt mở rộng được phân vùng thế nào, ngữ cảnh được quản lý ra sao, công việc được ủy quyền như thế nào, phiên được lưu trữ ra sao — cung cấp một ngôn ngữ chung để so sánh và đánh giá các hệ thống agent khác nhau.

**Thứ ba — So sánh kiến trúc đa bối cảnh:**
Bằng cách đối chiếu Claude Code với OpenClaw trên sáu chiều, chúng ta đã cho thấy cách bối cảnh triển khai, mục tiêu sản phẩm, và giả định người dùng định hình các lựa chọn kiến trúc — cung cấp căn cứ lý luận cho các nhà thiết kế hệ thống agent mới.

---

### 14.3 Nhìn Về Phía Trước

Claude Code đại diện cho một điểm trong một quỹ đạo đang di chuyển nhanh. Các phiên bản tương lai sẽ có khả năng lý luận tốt hơn, cửa sổ ngữ cảnh lớn hơn, và cơ chế ủy quyền tinh vi hơn. Nhưng các câu hỏi thiết kế cơ bản — làm thế nào để cân bằng tự chủ với kiểm soát, làm thế nào để quản lý ngữ cảnh dưới ràng buộc tài nguyên, làm thế nào để cho phép mở rộng mà không mất an toàn — sẽ vẫn còn đó.

Giá trị lâu dài của công trình như thế này không nằm ở mô tả về một hệ thống cụ thể mà ở việc xây dựng **ngôn ngữ và framework** để suy nghĩ về không gian thiết kế — một ngôn ngữ có thể được áp dụng khi các hệ thống cụ thể thay đổi nhưng các câu hỏi cơ bản vẫn còn.

Chúng ta đang ở giai đoạn đầu của một sự chuyển đổi quan trọng trong cách phần mềm được xây dựng. Các hệ thống như Claude Code không chỉ là công cụ mới — chúng đại diện cho một mô hình tương tác mới giữa con người và máy tính trong việc tạo ra phần mềm. Hiểu sâu về kiến trúc của chúng — không chỉ những gì chúng làm mà tại sao chúng được xây dựng theo cách đó — là bước đầu tiên để xây dựng thế hệ tiếp theo tốt hơn.

---

## Phụ Lục A: Cơ Sở Mã Nguồn

### A.1 Các Tệp Cốt Lõi

Cơ sở mã nguồn TypeScript (v2.1.88) bao gồm khoảng **1.884 tệp** với tổng cộng khoảng **512.000 dòng**. Các tệp quan trọng nhất:

| Tệp              | Kích thước | Trách nhiệm                                     |
| ---------------- | ---------- | ----------------------------------------------- |
| `main.tsx`       | 804KB      | Entry point, phân loại chế độ, thiết lập        |
| `query.ts`       | 68KB       | Vòng lặp agent cốt lõi, 5 bộ định hình ngữ cảnh |
| `QueryEngine.ts` | 47KB       | Wrapper hội thoại SDK/headless                  |
| `Tool.ts`        | 30KB       | Giao diện công cụ, kiểu dữ liệu, tiện ích       |
| `history.ts`     | 14KB       | Lịch sử prompt toàn cục                         |
| `mcp/client.ts`  | Lớn        | MCP client (8+ biến thể transport)              |
| `compact.ts`     | Lớn        | Engine nén ngữ cảnh                             |
| `AgentTool.tsx`  | Lớn        | Công cụ agent, điều phối subagent               |
| `runAgent.ts`    | Lớn        | Vòng đời agent 21 tham số                       |

Thư mục `tools/` chứa khoảng **42 thư mục con** triển khai các công cụ, mỗi thư mục có schema, mô tả, yêu cầu phân quyền, và logic thực thi tương ứng. Thư mục `commands/` chứa khoảng **86 thư mục con** cho các lệnh slash.

Các thư mục dịch vụ quan trọng bao gồm `services/tools/` (StreamingToolExecutor, toolOrchestration, toolExecution), `services/compact/` (engine nén), và `services/mcp/` (MCP client và cấu hình). Cơ sở hạ tầng phân quyền trải rộng qua `utils/permissions/` (đánh giá quy tắc, bộ phân loại), `hooks/useCanUseTool.tsx` (xử lý phân quyền), `types/permissions.ts` (định nghĩa chế độ), và `types/hooks.ts` (schema sự kiện).

Một điểm kỳ lạ về cấu trúc: `query.ts` (tệp) và `query/` (thư mục) cùng tồn tại. Tệp chứa vòng lặp query chính; thư mục chứa các module trợ giúp cho cấu hình vòng lặp và lắp ráp ngữ cảnh.

---

### A.2 Tính Khả Dụng Có Điều Kiện Của Công Cụ

Hàm `getAllBaseTools()` trong `tools.ts` xây dựng các bộ công cụ khác nhau tùy theo chế độ, bản build, môi trường, và feature flags. Mô hình có thể thấy ít nhất **3 công cụ** trong chế độ đơn giản (Bash, Read, Edit) hoặc **40+ công cụ** trong bản build nội bộ đầy đủ với tất cả tính năng được bật.

| Danh mục          | Ví dụ                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| Luôn có           | AgentTool, BashTool, FileReadTool, FileEditTool, FileWriteTool, SkillTool, WebFetchTool, WebSearchTool      |
| Theo môi trường   | GlobTool/GrepTool (trừ embedded), ConfigTool (chỉ ant), PowerShellTool (Windows)                            |
| Theo feature flag | TaskCreate/Get/Update/List (`todoV2`), EnterWorktreeTool (`worktree`), TeamTools (`swarms`), ToolSearchTool |
| Kiểm tra null     | SuggestBackgroundPRTool, WebBrowserTool, RemoteTriggerTool, MonitorTool, SleepTool                          |

---

### A.3 Phụ Thuộc Giữa Các Tệp

Đồ thị import bao gồm cấu trúc phụ thuộc sau: `QueryEngine.ts` ủy quyền cho `query.ts` để thực thi lượt. `query.ts` import từ `services/tools/` (StreamingToolExecutor, runTools) và `services/compact/` (autoCompact, buildPostCompactMessages). `QueryEngine.ts` import từ `memdir/` để lắp ráp bộ nhớ và prompt.

Mã nguồn tránh rõ ràng các import vòng tròn: `types/permissions.ts` được tách ra để phá vỡ các vòng import, và `setCachedClaudeMdContent()` trong `context.ts` tránh một vòng tròn qua đường dẫn permissions/filesystem.

---

## Phụ Lục B: Cơ Sở Bằng Chứng và Phương Pháp Luận

### B.1 Cơ Sở Bằng Chứng và Các Tầng Bằng Chứng

Các khẳng định trong bài báo này được căn cứ ở ba tầng bằng chứng:

- **Tầng A (được tài liệu sản phẩm xác nhận):** Các khẳng định rút ra từ tài liệu chính thức của Anthropic và các ấn phẩm kỹ thuật. Chúng xác lập ý định sản phẩm nhưng có thể không phản ánh triển khai nội bộ.

- **Tầng B (được mã nguồn xác minh):** Các khẳng định trích dẫn các tệp và hàm cụ thể trong codebase TypeScript đã trích xuất (v2.1.88, thu được từ việc trích xuất gói npm công khai). Đây là tầng bằng chứng mạnh nhất.

- **Tầng C (được tái tạo):** Các khẳng định được rút ra từ phân tích cộng đồng, so sánh cấu trúc OpenClaw, hoặc suy luận từ các mẫu mã. Chúng được trình bày với ngôn ngữ thận trọng.

Kho mã nguồn bao gồm khoảng **1.884 tệp** với tổng cộng khoảng **512.000 dòng TypeScript**. OpenClaw được sử dụng để hiệu chỉnh, không phải là nguồn sự thật.

---

### B.2 Quy Trình Phân Tích Không Gian Thiết Kế

Các câu hỏi thiết kế được xác định bằng cách kiểm tra từng hệ thống con để tìm các điểm lựa chọn lặp đi lặp lại nơi các thiết kế thay thế tồn tại trong các agent sản xuất khác. Câu trả lời của Claude Code cho mỗi câu hỏi được truy xuất qua các tệp nguồn và triển khai hàm cụ thể (bằng chứng Tầng B). Framework năm giá trị được xác định từ tài liệu chính thức và tuyên bố của người tạo ra (Tầng A), sau đó được truy xuất qua mười ba nguyên tắc thiết kế đến các quyết định kiến trúc.

Bảo tồn năng lực dài hạn được xử lý riêng như một góc nhìn đánh giá thay vì là giá trị thiết kế, vì nó không được phản ánh nổi bật như một động lực thiết kế trong kiến trúc hay các giá trị đã nêu của Anthropic. Kinh tế token phục vụ như một ràng buộc cắt ngang ràng buộc đồng thời tất cả năm giá trị, tiết lộ cách các lựa chọn hệ thống con riêng lẻ tương tác dưới áp lực tài nguyên chung.

---

### B.3 Giới Hạn

**Ảnh chụp tĩnh:** Phân tích phản ánh một phiên bản (v2.1.88). Feature flags (ví dụ `TRANSCRIPT_CLASSIFIER`, `CONTEXT_COLLAPSE`) tạo ra sự biến đổi ở thời gian build; các build target khác nhau có thể tạo ra các ứng dụng khác nhau về mặt chức năng.

**Nhận thức luận về kỹ thuật đảo ngược:** Mã nguồn tiết lộ cấu trúc được triển khai, luồng điều khiển, phụ thuộc, và cổng tính năng. Nó không thể xác nhận ý định thiết kế, các flag sản xuất được bật, tần suất runtime, hoặc hành vi chưa được phát hành.

**Phân tích một hệ thống:** Các phát hiện mô tả không gian thiết kế của Claude Code, không phải toàn bộ không gian thiết kế của coding agent. Các tổng quát hóa bị giới hạn.

**Ảnh chụp OpenClaw:** Phân tích OpenClaw phản ánh một trạng thái phát triển cụ thể và có thể không đại diện cho khả năng hiện tại của nó.

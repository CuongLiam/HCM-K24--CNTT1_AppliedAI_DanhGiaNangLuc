# Bài làm Applied AI

Họ tên:
Mã sinh viên:
Lớp:
Repository:
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot): Gemini

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Tôi dán hiện tượng B1, B2 cùng mã nguồn `JobController.java`, `JobService.java`, `JobRepository.java` và nhờ AI giải thích luồng xử lý của `GET /api/jobs` để tìm nguyên nhân. | AI giải thích luồng gọi từ `JobController.search` → `JobService.search` → `JobRepository.search`, chỉ ra 2 lỗi trong câu `@Query`: thiếu điều kiện `j.status = 'OPEN'` và dùng `j.skills = :skill` nên so sánh bằng tuyệt đối. | Giữ phần giải thích và đối chiếu trực tiếp với đặc tả Mục 3.4 để chắc chắn `skill` lọc theo chuỗi con không phân biệt hoa thường và `GET /api/jobs/{id}` vẫn trả được tin `CLOSED`. | Đọc lại `JobRepository.java`, `JobService.java` và viết test tái hiện B1, B2 trong `JobMatchBugFixTest`; chạy `.\gradlew.bat test --tests vn.rikkei.jobmatch.JobMatchBugFixTest` thấy B1, B2 fail đúng hiện tượng. |
| 2 | Tôi dán hiện tượng B3 cùng mã `ApplicationController.java`, `ApplicationService.java` và nhờ AI giải thích luồng nộp hồ sơ `POST /api/jobs/{id}/applications` rồi đề xuất test tái hiện + cách sửa tối thiểu cho B1, B2, B3. | AI chỉ ra `ApplicationService.apply` chưa kiểm tra `job.getStatus()`, đề xuất thêm kiểm tra `!"OPEN".equalsIgnoreCase(job.getStatus())` trả 409 `JOB_CLOSED`, đồng thời sửa `@Query` trong `JobRepository` thành `j.status = 'OPEN'` và `lower(j.skills) like concat('%', lower(:skill), '%')`. | Giữ cách sửa tối thiểu của AI; kiểm tra lại thứ tự kiểm tra để `JOB_CLOSED` được kiểm tra trước `ALREADY_APPLIED`, và dùng `@Transactional` trong `JobMatchBugFixTest` để dữ liệu test tự rollback. | Chạy `.\gradlew.bat test` (gồm `TuKiemTraTest` 2 test và `JobMatchBugFixTest` 4 test): cả 6 test đều PASS, `BUILD SUCCESSFUL`. |
| 3 | Tôi gửi đặc tả Mục 4.2.1 và 4.2.2 (`PATCH /api/applications/{id}/status` và `GET /api/jobs/{id}/applications`), yêu cầu AI thiết kế DTO, kiểm tra chuyển trạng thái và truy vấn sắp xếp theo `appliedAt` tăng dần. | AI sinh `UpdateApplicationStatusRequest` dùng `@NotBlank` + `@Pattern`, bổ sung `updateStatus` (kiểm tra bảng chuyển trạng thái hợp lệ và đóng `Job` khi `HIRED`) và `listByJob` trong `ApplicationService` + `ApplicationController`. | Giữ toàn bộ, đồng thời kiểm tra lại thứ tự kiểm tra tham số `status` trước `existsById` trong `listByJob` để tham số lạ luôn trả 400 `BAD_REQUEST` đúng theo phong cách của `JobService`. | Viết test trong `FresherFeaturesTest` (`updateStatus_validAndHiredClosesJob`, `updateStatus_validationAndTransitionErrors`, `listApplicationsByJob_orderingFilterAndErrors`) và chạy `.\gradlew.bat test` — PASS. |
| 4 | Tôi gửi đặc tả Mục 4.2.3 (`GET /api/jobs/stats`) và cấu trúc JSON đầu ra yêu cầu AI viết truy vấn thống kê `openJobs` và `applications` cho đủ 4 cấp độ. | AI tạo `JobStatsResponse`, thêm query `GROUP BY` trong `JobRepository` và `ApplicationRepository`, rồi ghép kết quả theo thứ tự `INTERN, FRESHER, JUNIOR, MIDDLE` trong `JobService.getStats()`. | Giữ cách dùng query `GROUP BY` + map mặc định `0L` vì không viết cứng dữ liệu mẫu và tính `applications` trên mọi trạng thái tin tuyển dụng theo đúng đề. | Viết test `jobStats_returnsAllFourLevelsInOrderAndReflectsClosedJob` kiểm tra cả trạng thái ban đầu và sau khi `HIRED` làm đóng tin; chạy `.\gradlew.bat test` (10/10 test PASS). |
| 5 |  |  |  |  |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | `src/main/java/vn/rikkei/jobmatch/job/JobRepository.java`, dòng 13–14 (gốc): câu `@Query` dùng `j.skills = :skill` nên chỉ khớp khi toàn bộ chuỗi `skills` bằng chính xác tham số truyền vào và phân biệt hoa thường. | Đổi điều kiện lọc `skill` trong `JobRepository.search` (dòng 15) thành `lower(j.skills) like concat('%', lower(:skill), '%')`. | `JobMatchBugFixTest#b1_filterBySkillCaseInsensitiveSubstring` (chạy `.\gradlew.bat test`: kiểm tra `skill=java`, `skill=sql`, `level=FRESHER&skill=SQL` đều PASS). |
| B2 | `src/main/java/vn/rikkei/jobmatch/job/JobRepository.java`, dòng 13–14 (gốc): câu `@Query` của `search` không có điều kiện lọc theo trạng thái `OPEN`, nên trả về cả tin `CLOSED`. | Thêm `j.status = 'OPEN'` vào mệnh đề `where` của `JobRepository.search` (dòng 13). | `JobMatchBugFixTest#b2_listJobsOnlyReturnsOpenJobs` (chạy `.\gradlew.bat test`: mọi phần tử đều `OPEN`, không có `Middle DevOps`, `skill=kubernetes` trả 0 kết quả, `GET /api/jobs/4` vẫn trả 200 `CLOSED` — PASS). |
| B3 | `src/main/java/vn/rikkei/jobmatch/application/ApplicationService.java`, dòng 24–30 (gốc): hàm `apply` tìm `Job` xong chỉ kiểm tra trùng hồ sơ (`ALREADY_APPLIED`) mà không kiểm tra trạng thái tin tuyển dụng đã đóng hay chưa. | Thêm kiểm tra `if (!"OPEN".equalsIgnoreCase(job.getStatus()))` ngay sau khi tìm `Job` (dòng 27–29) để ném `BusinessException(HttpStatus.CONFLICT, "JOB_CLOSED", "Tin tuyển dụng đã đóng")`. | `JobMatchBugFixTest#b3_applyToClosedJobReturns409JobClosed` và `applyToOpenJobSucceedsAndDuplicateReturnsAlreadyApplied` (chạy `.\gradlew.bat test`: nộp vào job id=4 trả 409 `JOB_CLOSED`, nộp job `OPEN` vẫn trả 201 `SUBMITTED` — PASS). |

## 3. Tính năng AI POST /api/ai/match (Mục 4.3)

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra

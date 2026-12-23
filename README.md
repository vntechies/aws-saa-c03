# 🎓 AWS Solutions Architect Associate (SAA-C03) - Tài Liệu Ôn Thi

> Tài liệu do [Sophie Nguyen Thu Thuy](https://vntechies.dev/authors/sophie) biên soạn cho [VNTechies](https://vntechies.dev), cộng đồng Cloud, DevOps, Data và AI của người Việt.
>
> - Chưa biết bắt đầu từ đâu: [Lộ trình học AWS và chứng chỉ theo vai trò](https://vntechies.dev/aws-certification-paths)
> - Kinh nghiệm thi: [bài viết về SAA-C03](https://vntechies.dev/blog/aws-certs/kinh-nghiem-thi-chung-chi-aws-certified-solutions-architect-associate)
> - Cần mentor và lịch học: [Khóa học AWS Solutions Architect Associate](https://vntechies.dev/courses/aws/saa/gioi-thieu)

## 📌 Giới Thiệu

Đây là bộ tài liệu ôn thi AWS SAA-C03 được tổ chức theo **phương pháp tình huống thực tế** (scenario-based approach), giúp bạn:
- ✅ Hiểu sâu cách áp dụng dịch vụ AWS vào bài toán thực tế
- ✅ Nắm vững các mẫu kiến trúc (architecture patterns) thường gặp trong đề thi
- ✅ So sánh và chọn đúng dịch vụ cho từng tình huống
- ✅ Tránh các sai lầm phổ biến khi thiết kế giải pháp

## 🗂️ Cấu Trúc Tài Liệu (Hoàn Toàn Mới)

### 📚 Phần 1: Kiến Thức Nền Tảng
- **A-nen-tang-kien-truc.md** - Các nguyên tắc thiết kế kiến trúc AWS (Well-Architected Framework)
- **B-bao-mat-compliance.md** - Bảo mật, IAM, và tuân thủ (Security Domain - 30%)

### 🏗️ Phần 2: Các Mẫu Kiến Trúc Phổ Biến
- **C-kien-truc-web-app.md** - Kiến trúc ứng dụng web (compute, load balancing, auto scaling)
- **D-kien-truc-luu-tru.md** - Chiến lược lưu trữ và backup (storage patterns)
- **E-kien-truc-database.md** - Thiết kế database cho các use case khác nhau

### 📊 Phần 3: Kịch Bản Thi Thực Tế
- **K-kich-ban-thi.md** - 50+ kịch bản thi thực tế với lời giải chi tiết
- **L-quyet-dinh-nhanh.md** - Decision trees và flowcharts để chọn dịch vụ
- **M-keywords-mapping.md** - Từ khóa trong đề thi → Dịch vụ AWS tương ứng

### 🔍 Phần 4: Tham Khảo Nhanh
- **Q-service-comparisons.md** - Bảng so sánh các dịch vụ tương tự nhau

## 🎯 Cách Sử Dụng Hiệu Quả

### Giai Đoạn 1: Xây Dựng Nền Tảng (Tuần 1-2)
1. Đọc **A-nen-tang-kien-truc.md** - Hiểu 6 trụ cột của Well-Architected Framework
2. Đọc **B-bao-mat-compliance.md** - Nắm vững IAM và security (chiếm 30% điểm thi)
3. Ghi nhớ **Shared Responsibility Model**

### Giai Đoạn 2: Học Các Mẫu Kiến Trúc (Tuần 3-4)
1. Học theo thứ tự: **C → D → E** (từ compute đến database)
2. Vẽ lại các architecture diagrams
3. Làm bài tập ở cuối mỗi file

### Giai Đoạn 3: Luyện Giải Bài Toán (Tuần 5)
1. Làm **K-kich-ban-thi.md** - Luyện 50+ câu hỏi thực tế
2. Sử dụng **L-quyet-dinh-nhanh.md** để ra quyết định nhanh

### Giai Đoạn 4: Ôn Tập và Thi Thử (Tuần 6)
1. Xem lại **M-keywords-mapping.md** - Nhận diện từ khóa trong đề
2. Dùng **Q-service-comparisons.md** để ôn tập nhanh
3. Làm đề thi thử và xem lại phần yếu

## 📊 Phân Bổ Thời Gian Học

| Giai Đoạn | Nội Dung | Thời Gian | Ưu Tiên |
|-----------|----------|-----------|---------|
| **Tuần 1-2** | Nền tảng (A, B) | 15-20h | 🔴 Bắt buộc |
| **Tuần 3-4** | Kiến trúc (C, D, E) | 25-30h | 🔴 Bắt buộc |
| **Tuần 5** | Bài toán (K) | 20-25h | 🟠 Quan trọng |
| **Tuần 6** | Ôn tập (L, M, Q) | 10-15h | 🟡 Tổng hợp |

**Tổng thời gian:** 70-90 giờ học

## 🎯 Mục Tiêu Từng Domain

### Domain 1: Secure Architectures (30% - ~20 câu)
- **Mục tiêu:** Trả lời đúng 16-18/20 câu
- **Tập trung:** IAM, encryption, network security, compliance
- **File học:** B, K

### Domain 2: Resilient Architectures (26% - ~17 câu)
- **Mục tiêu:** Trả lời đúng 14-15/17 câu
- **Tập trung:** High availability, fault tolerance, disaster recovery
- **File học:** C, D, E, K

### Domain 3: High-Performing Architectures (24% - ~16 câu)
- **Mục tiêu:** Trả lời đúng 13-14/16 câu
- **Tập trung:** Compute, storage, database, caching, CDN
- **File học:** C, D, E, K

### Domain 4: Cost-Optimized Architectures (20% - ~13 câu)
- **Mục tiêu:** Trả lời đúng 10-12/13 câu
- **Tập trung:** Pricing models, cost management, right-sizing
- **File học:** C, D, E, K

**Điểm đỗ:** 720/1000 (~72%) → Cần đúng ~47-50/65 câu

## 💡 Chiến Lược Thi

### Trước Khi Thi (1 tuần)
- [ ] Xem lại **M-keywords-mapping.md** mỗi ngày
- [ ] Làm lại **K-kich-ban-thi.md** ít nhất 2 lần
- [ ] Xem **L-quyet-dinh-nhanh.md** để nhớ decision trees
- [ ] Ôn **Q-service-comparisons.md** - các dịch vụ dễ nhầm lẫn

### Trong Phòng Thi
1. **Đọc kỹ câu hỏi:** Tìm keywords (cost-effective, serverless, highly available, etc.)
2. **Loại trừ đáp án sai:** Thường có 2 đáp án sai rõ ràng
3. **So sánh 2 đáp án còn lại:** Dựa vào requirements cụ thể
4. **Đánh dấu câu khó:** Quay lại sau, đừng mắc kẹt
5. **Kiểm tra lại:** Dành 15-20 phút cuối để review

### Mẹo Nhận Diện Đáp Án
- **"Most cost-effective"** → Reserved Instances, S3 Intelligent-Tiering, Spot Instances
- **"Serverless"** → Lambda, Fargate, Aurora Serverless, DynamoDB
- **"Least operational overhead"** → Managed services (RDS, ElastiCache, ECS Fargate)
- **"Real-time"** → Kinesis Data Streams, DynamoDB Streams
- **"Highly available"** → Multi-AZ, Auto Scaling, ELB
- **"Disaster recovery"** → S3 Cross-Region Replication, Aurora Global Database

## 📚 Tài Nguyên Bổ Sung

### AWS Official
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Whitepapers](https://aws.amazon.com/whitepapers/)

### Practice Tests
- AWS Skill Builder (Official Practice Exam)
- Tutorials Dojo (Jon Bonso)
- Whizlabs Practice Tests

### Hands-On Labs
- AWS Free Tier (12 tháng miễn phí)
- AWS Workshops (workshops.aws)
- CloudQuest (gamified learning)

## ✅ Checklist Trước Khi Thi

### Kiến Thức Core (Phải Biết 100%)
- [ ] IAM: Users, Groups, Roles, Policies
- [ ] EC2: Instance types, pricing, placement groups
- [ ] S3: Storage classes, lifecycle, versioning
- [ ] VPC: Subnets, Route Tables, Security Groups, NACLs
- [ ] RDS vs DynamoDB: Khi nào dùng cái nào
- [ ] ELB: ALB vs NLB vs GWLB
- [ ] Auto Scaling: Policies, target tracking
- [ ] CloudWatch: Metrics, Alarms, Logs

### Kiến Thức Quan Trọng (Phải Biết 80%)
- [ ] Lambda: Limitations, use cases
- [ ] ECS/EKS/Fargate: So sánh
- [ ] Aurora: Global Database, Serverless
- [ ] ElastiCache: Redis vs Memcached
- [ ] Route 53: Routing policies (7 loại)
- [ ] CloudFront: Use cases, signed URLs
- [ ] KMS: Encryption types
- [ ] CloudFormation: IaC basics

### Kiến Thức Nên Biết (Biết 50-60%)
- [ ] Step Functions, SQS, SNS, EventBridge
- [ ] Kinesis: Data Streams vs Firehose
- [ ] Athena, Glue, EMR
- [ ] Direct Connect, Transit Gateway
- [ ] Systems Manager: Session Manager, Parameter Store
- [ ] AWS Organizations, Control Tower

## 🎯 Điểm Khác Biệt Của Tài Liệu Này

✅ **Tổ chức theo tình huống thực tế** - không theo danh sách dịch vụ khô khan
✅ **Decision trees và flowcharts** - giúp chọn dịch vụ nhanh chóng
✅ **50+ kịch bản thi thực tế** - với lời giải chi tiết
✅ **Keywords mapping** - nhận diện yêu cầu đề bài ngay lập tức
✅ **So sánh chi tiết** - các dịch vụ dễ nhầm lẫn
✅ **Tiếng Việt tự nhiên** - không phải bản dịch máy

## 📞 Hỗ Trợ

Nếu có thắc mắc hoặc cần giải đáp thêm:
- Đọc kỹ phần "Câu Hỏi Thường Gặp" ở cuối mỗi file
- Tham gia AWS Community Vietnam
- Thực hành hands-on trên AWS Free Tier

---

**Chúc bạn học tốt và đạt chứng chỉ AWS SAA-C03! 🎉**

*Cập nhật lần cuối: Tháng 2/2026*

---

## 🎨 Bonus: Visual Architecture Diagrams

**P-architecture-diagrams.md** được thêm vào để cung cấp:
- ✅ 10 architecture patterns với ASCII diagrams
- ✅ Component explanations và traffic flows
- ✅ Cost comparisons (Traditional vs Serverless)
- ✅ Decision trees cho từng pattern
- ✅ Disaster Recovery strategies với visual comparison
- ✅ Multi-layer caching architecture

**Cách sử dụng:**
1. Đọc pattern description trong các file C, D, E
2. Xem visual diagram trong file P
3. Vẽ lại diagrams để nhớ architecture
4. Áp dụng vào kịch bản thi trong file K


---

## 📊 Additional Resource: Service Comparisons

**Q-service-comparisons.md** provides comprehensive comparison tables:
- ✅ 80+ AWS services compared side-by-side
- ✅ 10 major categories (Compute, Storage, Database, etc.)
- ✅ Feature-by-feature comparisons with pricing
- ✅ Decision matrices for quick selection
- ✅ Real-world examples and use cases
- ✅ Cost comparisons with calculations

**Categories Covered:**
1. Compute Services (EC2, Lambda, Fargate, ECS, EKS)
2. Storage Services (S3, EBS, EFS, FSx)
3. Database Services (RDS, Aurora, DynamoDB, Redshift, ElastiCache)
4. Networking & Content Delivery (ALB, NLB, CloudFront, Route 53)
5. Security & Identity (Security Groups, NACLs, IAM, KMS)
6. Application Integration (SQS, SNS, EventBridge, Kinesis)
7. Analytics & Big Data (Athena, Redshift, EMR, Kinesis)
8. Management & Governance (CloudWatch, CloudTrail, Config, X-Ray)
9. Migration & Transfer (DataSync, Storage Gateway, Snow Family)
10. Developer Tools (CodeCommit, CodeBuild, CodeDeploy, CodePipeline)


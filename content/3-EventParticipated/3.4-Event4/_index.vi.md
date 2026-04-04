---
title: "Event 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch "Cloud Native & Infrastructure – Kubernetes, Elixir & IaC"

### Mục Đích Của Sự Kiện

- Giới thiệu các công nghệ nền tảng trong hệ thống cloud-native hiện đại
- Cung cấp kiến thức về Kubernetes, DevOps và Infrastructure as Code
- Chia sẻ tư duy thiết kế hệ thống resilient và scalable
- Giúp người tham dự hiểu rõ hơn về cách vận hành hệ thống production

### Danh Sách Diễn Giả

- **Bao Huynh** - Junior Cloud Native Developer, Endava Vietnam; Founder / Head Lab, ITea Lab
- **Nguyen Ta Minh Triet** - R&D Member at ITea Lab, Swinburne Vietnam; SAP Developer Intern, Bosch GSV
- **Thinh Nguyễn** - FCAJ Cloud Engineer Trainee

### Nội Dung Nổi Bật

#### 1. Kubernetes và Amazon EKS

Kubernetes là nền tảng điều phối container, hỗ trợ triển khai application, scaling, self-healing và load balancing. Có thể xem Kubernetes như một lớp vận hành cho hệ thống phân tán hiện đại.

Amazon EKS là dịch vụ Kubernetes được AWS quản lý, trong đó AWS phụ trách control plane như API server, etcd và high availability. Phần worker nodes và application vẫn do người dùng quản lý thông qua EC2 hoặc Fargate.

Điểm nổi bật:

- EKS giúp giảm công sức setup Kubernetes và tích hợp tốt với hệ sinh thái AWS
- Kubernetes thuần phù hợp khi cần tránh vendor lock-in, hỗ trợ multi-cloud hoặc muốn tùy chỉnh sâu hơn
- Kiến trúc EKS thường gồm control plane do AWS quản lý, worker nodes, VPC và load balancer như ALB hoặc NLB

Insight chính:

- EKS phù hợp khi cần triển khai nhanh và đơn giản hóa vận hành
- Kubernetes thuần phù hợp khi cần mức độ linh hoạt và kiểm soát cao hơn
- Điều quan trọng không nằm ở việc chọn công cụ nào, mà là chọn đúng trade-off cho hệ thống

#### 2. Elixir, BEAM và Fault-Tolerance

Elixir là ngôn ngữ lập trình functional chạy trên BEAM, máy ảo Erlang nổi tiếng về khả năng chịu lỗi và concurrency. Mô hình process của Elixir sử dụng lightweight process, không chia sẻ memory và giao tiếp qua message passing.

Lợi ích chính:

- Không cần lock trong nhiều tình huống đồng thời
- Hạn chế race condition
- Scale tốt trong hệ thống nhiều process

Khả năng chịu lỗi được xây dựng theo triết lý "Let it crash", nghĩa là thay vì cố xử lý mọi lỗi bằng defensive programming, hệ thống được thiết kế để tự phục hồi khi process bị lỗi.

OTP cung cấp các thành phần quan trọng như:

- Supervisor tree
- GenServer
- Restart strategy

Các cơ chế này giúp hệ thống tự restart process khi có sự cố. Ngoài ra, Elixir còn có hệ sinh thái tooling như Mix, Hex, ExUnit và Observer, cho thấy sự gắn kết chặt chẽ giữa phát triển và vận hành.

Insight chính:

- Hệ thống hiện đại không nên chỉ cố tránh lỗi, mà cần được thiết kế để recover tốt khi lỗi xảy ra
- Elixir tiếp cận theo hướng resilience-first, khác với cách defensive programming phổ biến trong nhiều backend truyền thống

#### 3. Infrastructure as Code

Infrastructure as Code là cách quản lý hạ tầng bằng code thay vì thao tác thủ công. Cách tiếp cận này mang lại automation, reproducibility và version control cho hệ thống.

Terraform được giới thiệu như một công cụ declarative hỗ trợ multi-cloud, với cấu trúc cơ bản gồm:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `providers.tf`

Ở mức nâng cao, Terraform có thể tổ chức theo:

- `modules`
- `environment`
- `bootstrap`

Ngoài Terraform, sự kiện cũng đề cập đến:

- AWS CloudFormation, công cụ IaC gốc của AWS sử dụng YAML hoặc JSON
- AWS CDK, cho phép mô tả hạ tầng bằng code như TypeScript hoặc Python theo mô hình App, Stack và Construct
- LocalStack, công cụ mô phỏng AWS trên local để test hệ thống mà không phát sinh nhiều chi phí

Insight chính:

- Sự khác biệt giữa các tool không quan trọng bằng cách tổ chức structure và kỷ luật triển khai
- CDK phù hợp với developer làm việc sâu với AWS
- Terraform phù hợp khi cần multi-cloud và ecosystem rộng hơn

### Những Gì Học Được

#### Tư Duy Công Nghệ

- Hiểu rõ hơn cách thiết kế hệ thống cloud-native trong môi trường production
- Nhận ra tầm quan trọng của trade-off khi lựa chọn công nghệ
- Tiếp cận tư duy xây dựng hệ thống resilient và scalable

#### Kiến Thức Kỹ Thuật

- Làm quen với Kubernetes và Amazon EKS
- Hiểu sơ bộ về fault-tolerant system thông qua Elixir và BEAM
- Nắm được vai trò của Infrastructure as Code trong quản lý hạ tầng
- Có cái nhìn tổng quan về cách deploy và vận hành hệ thống production

#### Ứng Dụng Vào Công Việc

- Có thể áp dụng tư duy IaC trong quản lý hệ thống
- Hiểu rõ hơn cách deploy ứng dụng container và tổ chức hạ tầng
- Có thêm định hướng trong việc xây dựng hệ thống scalable và DevOps pipeline trong tương lai

### Trải nghiệm trong event

Sự kiện mang lại góc nhìn rõ ràng hơn về các công nghệ nền tảng trong hệ thống cloud-native như Kubernetes, EKS, Elixir và Infrastructure as Code. Nội dung được trình bày theo hướng vừa có kiến thức nền tảng, vừa liên hệ với vận hành production, nên giúp việc tiếp cận trở nên trực quan hơn.

Một số phần như fault-tolerance trên BEAM hay sự khác biệt giữa các công cụ IaC còn mang tính chuyên sâu, vì vậy phần lớn kiến thức được tiếp cận ở mức tổng quan. Dù vậy, sự kiện vẫn giúp hình dung rõ hơn cách các hệ thống hiện đại được thiết kế để scale tốt, chịu lỗi tốt và có khả năng tự động hóa cao trong vận hành.

### Bài học rút ra

- Không có công nghệ tốt nhất cho mọi trường hợp, chỉ có lựa chọn phù hợp với bối cảnh hệ thống
- Hệ thống hiện đại cần được thiết kế để chịu lỗi và tự phục hồi
- Infrastructure nên được quản lý bằng code thay vì thao tác thủ công
- DevOps và cloud-native là nền tảng quan trọng trong các hệ thống quy mô lớn

### Một số hình ảnh khi tham gia sự kiện

![Hình ảnh sự kiện 1](/images/events/event4_1.jpg)

![Hình ảnh sự kiện 2](/images/events/event4_2.jpg)

![Hình ảnh sự kiện 3](/images/events/event4_3.jpg)

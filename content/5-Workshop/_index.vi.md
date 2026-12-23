---
title: "Workshop"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

## Hệ thống Lưu trữ Nội bộ Cô lập bằng S3 VPC Endpoint

Workshop này hướng dẫn xây dựng và kiểm thử dự án **s3vault-dev**, cho phép EC2 trong private subnet truy cập Amazon S3 qua S3 Gateway VPC Endpoint. VPC không có Internet Gateway hoặc NAT Gateway. IAM Role, VPC Endpoint Policy và S3 Bucket Policy giới hạn quyền truy cập theo nguyên tắc đặc quyền tối thiểu.

## Nội dung workshop

1. [Overview (Tổng quan)](5.1-Workshop-overview/)
2. [Prerequisite (Điều kiện tiên quyết)](5.2-Prerequiste/)
3. [Mô tả kiến trúc hệ thống](5.3-S3-vpc/)
4. [Các bước thực hành chi tiết](5.4-S3-onprem/)
   - [Bước 1 — Chuẩn bị IAM và S3](5.4-S3-onprem/5.4.1-prepare/)
   - [Bước 2 — Dựng VPC cô lập](5.4-S3-onprem/5.4.2-create-interface-enpoint/)
   - [Bước 3 — Triển khai EC2 private và kết nối qua EICE](5.4-S3-onprem/5.4.5-ec2-private/)
   - [Bước 4 — Tạo S3 Gateway Endpoint và kiểm tra luồng](5.4-S3-onprem/5.4.3-test-endpoint/)
   - [Bước 5 — Áp dụng Endpoint Policy và Bucket Policy](5.4-S3-onprem/5.4.4-dns-simulation/)
   - [Bước 6 — Mô phỏng on-premises với Interface Endpoint (tùy chọn)](5.4-S3-onprem/5.4.6-interface-onprem/)
5. [Kiểm thử](5.5-Policy/)
6. [Dọn dẹp tài nguyên](5.6-Cleanup/)

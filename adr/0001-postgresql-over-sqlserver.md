# ADR-0001: Chọn PostgreSQL thay vì SQL Server cho module billing mới

- **Status**: Accepted
- **Date**: 2026-07-13
- **Tags**: database, billing, cost, portability
- **Note**: Example ADR (minh họa format). Sẽ thay bằng ADR thật từ kinh nghiệm thực tế.

## Context

Dự án energy billing/CRM cần thêm module tính toán hóa đơn cho thị trường mới. Module hiện tại đang chạy trên SQL Server, team cân nhắc DB cho module mới.

- Vấn đề: License SQL Server đắt, cần chạy được cả on-prem lẫn cloud
- Stakeholders: Team dev, DevOps, Khách hàng
- Ràng buộc: Phải tương thích .NET 10, hỗ trợ transaction, performance cao cho batch tính toán

## Options Considered

### Option 1: SQL Server (giữ nguyên stack hiện tại)
- **Ưu điểm**: Team đã quen, tooling tốt, EF Core support first-class
- **Nhược điểm**: License cost cao khi scale, lock-in Microsoft, khó chạy on-prem ở khách hàng Linux

### Option 2: PostgreSQL
- **Ưu điểm**: Open source, miễn phí, chạy mọi platform, performance mạnh, JSON support tốt
- **Nhược điểm**: Team cần học thêm, một số tooling .NET kém hơn SQL Server

### Option 3: SQLite + upgrade sau
- **Ưu điểm**: Nhanh nhất để start, 0 setup
- **Nhược điểm**: Không phù hợp production multi-user, không scale

## Decision

Chọn **Option 2: PostgreSQL** vì:
- Giảm license cost đáng kể khi scale
- Khách hàng on-prem Linux có thể tự host
- EF Core 10 support PostgreSQL tốt qua Npgsql
- JSON column hữu ích cho lưu config billing linh hoạt

## Consequences

**Tích cực**:
- Giảm cost vận hành
- Tăng tính portability
- Team học thêm 1 DB skill có giá trị thị trường

**Tiêu cực / Trade-off**:
- Team cần thời gian onboarding PostgreSQL (1-2 tuần)
- Một số stored procedure cũ phải viết lại
- Cần setup CI/CD riêng cho PostgreSQL

**Follow-up**:
- Viết migration guide cho team
- Setup PostgreSQL dev environment bằng Docker
- Đánh giá lại sau 3 tháng

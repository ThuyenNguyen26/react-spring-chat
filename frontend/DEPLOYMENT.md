# Deployment Guide

## Files cần biết

### Files KHÔNG commit (chứa thông tin nhạy cảm):
- `.env` - Chứa AWS credentials và config
- `AWS_SETUP.md` - Hướng dẫn với thông tin thực tế
- `AWS_DEPLOYMENT_CHECKLIST.md` - Checklist với thông tin thực tế

### Files CÓ THỂ commit:
- `AWS_SETUP.template.md` - Template hướng dẫn (không có thông tin nhạy cảm)
- `.gitlab-ci.yml` - CI/CD config (dùng biến môi trường)
- `next.config.mjs` - Next.js config

## Setup AWS Deployment

### 1. Copy template
```bash
cp AWS_SETUP.template.md AWS_SETUP.md
```

### 2. Làm theo hướng dẫn trong `AWS_SETUP.md`
- Tạo S3 bucket
- Tạo CloudFront distribution
- Tạo IAM user
- Lưu credentials vào file

### 3. Thêm GitLab CI/CD Variables
Vào GitLab → Settings → CI/CD → Variables, thêm:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_DEFAULT_REGION`
- `S3_BUCKET`
- `CLOUDFRONT_DISTRIBUTION_ID`
- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_SOCKET_URL`

### 4. Deploy
```bash
git add .
git commit -m "Setup deployment"
git push origin develop
```

## Thông tin quan trọng

### S3 Bucket
- Name: (xem trong `.env` hoặc `AWS_SETUP.md`)
- Region: `ap-southeast-1`

### CloudFront
- Distribution ID: (xem trong `.env` hoặc `AWS_SETUP.md`)
- Domain: (xem trong `.env` hoặc `AWS_SETUP.md`)

### IAM User
- Username: `gitlab-ci-ktpm-chat`
- Credentials: (xem trong `.env` hoặc `AWS_SETUP.md`)

## Security Notes

⚠️ **QUAN TRỌNG**:
1. KHÔNG commit file `.env` lên Git
2. KHÔNG commit file `AWS_SETUP.md` lên Git (có credentials)
3. KHÔNG share AWS credentials qua chat/email
4. Dùng GitLab CI/CD Variables cho secrets
5. Nếu credentials bị lộ, xóa Access Key ngay và tạo mới

## Troubleshooting

### Pipeline failed
1. Check GitLab CI/CD Variables đã thêm đủ chưa
2. Check AWS credentials còn valid không
3. Check S3 bucket name và region đúng chưa

### 403 Forbidden
1. Check S3 bucket policy
2. Check Block Public Access đã tắt chưa

### 404 Not Found
1. Check Static Website Hosting đã enable chưa
2. Check CloudFront default root object = `index.html`

## Chi phí

### Free Tier (12 tháng đầu)
- S3: 5GB storage, 20K GET, 2K PUT
- CloudFront: 1TB transfer, 10M requests

### Sau Free Tier
- Ước tính: $1-5/month cho traffic nhỏ

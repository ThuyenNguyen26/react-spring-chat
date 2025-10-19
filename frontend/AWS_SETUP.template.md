# Hướng dẫn Setup AWS S3 + CloudFront

> ⚠️ **LƯU Ý**: File này là template. Copy thành `AWS_SETUP.md` và điền thông tin thực tế của bạn.

## Bước 1: Tạo S3 Bucket

**Bucket name**: `your-app-name-frontend`
**Region**: `ap-southeast-1` (Singapore)

### Cấu hình Static Website Hosting

1. Vào S3 bucket
2. Tab **Properties** → **Static website hosting** → **Edit**:
   - Enable
   - Hosting type: **Host a static website**
   - Index document: `index.html`
   - Error document: `index.html` (cho Next.js routing)
3. Save changes
4. Copy **Bucket website endpoint**

### Cập nhật Bucket Policy

Vào tab **Permissions** → **Bucket policy**, thêm policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

### Bỏ Block Public Access

Vào tab **Permissions** → **Block public access** → **Edit**:
- Bỏ chọn "Block all public access"
- Confirm

## Bước 2: Tạo CloudFront Distribution

1. AWS Console → CloudFront → **Create distribution**

2. **Origin settings**:
   - Origin domain: `your-bucket.s3-website-ap-southeast-1.amazonaws.com`
     ⚠️ **QUAN TRỌNG**: Dùng **website endpoint**, KHÔNG phải bucket endpoint!
   - Protocol: **HTTP only**

3. **Default cache behavior**:
   - Viewer protocol policy: **Redirect HTTP to HTTPS**
   - Allowed HTTP methods: **GET, HEAD**
   - Cache policy: **CachingOptimized**

4. **Settings**:
   - Price class: **Use only North America and Europe** (free tier)
   - Default root object: `index.html`

5. Click **Create distribution**

6. Copy thông tin:
   - **Distribution ID**: (lưu lại)
   - **Distribution domain name**: (lưu lại)

## Bước 3: Tạo IAM User cho GitLab CI

### 3.1. Tạo Custom Policy

1. AWS Console → **IAM** → **Policies** → **Create policy**
2. Chọn tab **JSON**, paste policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET-NAME",
        "arn:aws:s3:::YOUR-BUCKET-NAME/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetInvalidation",
        "cloudfront:ListInvalidations"
      ],
      "Resource": "*"
    }
  ]
}
```

3. Policy name: `GitLabCIDeployPolicy`

### 3.2. Tạo IAM User

1. **IAM** → **Users** → **Create user**
2. User name: `gitlab-ci-deploy`
3. Attach policy `GitLabCIDeployPolicy`

### 3.3. Tạo Access Key

1. Click vào user → **Security credentials** → **Create access key**
2. Use case: **Application running outside AWS**
3. ⚠️ **LƯU LẠI NGAY** Access Key ID và Secret Access Key

## Bước 4: Cấu hình GitLab CI/CD Variables

Vào GitLab Project → **Settings** → **CI/CD** → **Variables**, thêm:

| Key | Value | Protected | Masked |
|-----|-------|-----------|--------|
| `AWS_ACCESS_KEY_ID` | (từ IAM User) | ✓ | ✓ |
| `AWS_SECRET_ACCESS_KEY` | (từ IAM User) | ✓ | ✓ |
| `AWS_DEFAULT_REGION` | `ap-southeast-1` | ✓ | - |
| `S3_BUCKET` | (tên bucket) | ✓ | - |
| `CLOUDFRONT_DISTRIBUTION_ID` | (từ CloudFront) | ✓ | - |
| `NEXT_PUBLIC_API_URL` | (backend URL) | ✓ | - |
| `NEXT_PUBLIC_SOCKET_URL` | (socket URL) | ✓ | - |

## Bước 5: Deploy

```bash
git add .
git commit -m "Setup AWS deployment"
git push origin develop
```

## Chi phí ước tính (Free Tier)

### S3
- 5GB storage: **FREE**
- 20,000 GET requests: **FREE**
- 2,000 PUT requests: **FREE**

### CloudFront
- 1TB data transfer: **FREE** (12 tháng đầu)
- 10M requests: **FREE** (12 tháng đầu)

### Sau Free Tier
- Ước tính: **$1-5/month** cho traffic nhỏ

## Troubleshooting

### Lỗi 403 Forbidden
- Check bucket policy
- Check CloudFront origin settings

### Lỗi 404 Not Found
- Check static website hosting enabled
- Check default root object

### Pipeline failed
- Check GitLab CI/CD variables
- Verify AWS credentials

## Security Best Practices

1. ✅ Enable S3 bucket encryption (SSE-S3)
2. ✅ Use CloudFront HTTPS only
3. ✅ Restrict IAM user permissions
4. ✅ Never commit AWS credentials to Git
5. ✅ Use GitLab CI/CD Variables for secrets

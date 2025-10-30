# tf-module-kms

KMS key management module with automatic rotation and alias support.

## Features

- Automatic key rotation enabled by default
- Key aliases for easy reference
- Custom key policies
- Multi-region key support
- Configurable deletion window

## Usage

```hcl
module "encryption_key" {
  source = "./tf-module-kms"

  description         = "Encryption key for S3 buckets"
  environment         = "production"
  alias_name          = "s3-encryption"
  enable_key_rotation = true

  tags = {
    Application = "storage"
  }
}

# Use in S3 bucket
resource "aws_s3_bucket_server_side_encryption_configuration" "bucket" {
  bucket = aws_s3_bucket.this.id

  rule {
    apply_server_side_encryption_by_default {
      kms_master_key_id = module.encryption_key.key_arn
      sse_algorithm     = "aws:kms"
    }
  }
}
```

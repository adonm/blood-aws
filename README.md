# blood-aws (`aws`)

[![BloodPkg](https://bloodpkg.org/badge/adonm/blood-aws.svg)](https://bloodpkg.org/pkg/adonm/blood-aws/)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero FFI) **AWS Signature Version 4 (`AWS4-HMAC-SHA256`)** request signer, **S3 URI & XML** helpers (`ListObjectsV2` and multipart uploads), **Amazon S3 Tables** ARN / control-plane / Iceberg REST catalog helpers, and **multi-cloud URI resolver** (`hf://`, `gs://`, `az://`, `abfs://`, `abfss://`, `r2://`).

## Features

- **AWS Signature Version 4 (`sign_v4`, `presign_v4`)** — header signing and query-string presigned URLs (`X-Amz-Algorithm=AWS4-HMAC-SHA256`, `X-Amz-Expires` bounds-validated `1..=604800`, optional STS `X-Amz-Security-Token`, `PayloadHash` modes `.Hashed(bytes)` / `.Unsigned` / `.Prehashed(hex)`), RFC 3986 percent-encoding (`aws_uri_encode`), canonical query/header sorting & deduplication, and UTC `YYYYMMDDTHHMMSSZ` formatting (`format_amz_date`) — verified bit-for-bit against the official Amazon S3 `GetObject` SigV4 and presigned URL test vectors.
- **S3 URIs, Typed Request Builders & XML** — `S3Uri.parse` (`s3://`, `s3a://`, `s3n://`) with path-style and virtual-hosted-style URL formatting (`S3Uri.to_http_url`), SigV4-signed S3 request builders (`s3_get_object_request`, `s3_head_object_request`, `s3_put_object_request`, `s3_delete_object_request`, `s3_list_objects_v2_request`, `s3_presign_object_url`), pure-Blood `pkg/xml`-backed XML helpers for `ListObjectsV2` (`parse_list_objects_v2_xml`), batch `DeleteObjects` (`build_delete_objects_xml`, `parse_delete_objects_xml`), multipart uploads (`parse_initiate_multipart_upload_id`, `build_complete_multipart_xml`), and structured S3 XML errors (`parse_s3_error_xml`, `S3XmlError`).
- **Structured Error & Retryability Classification** — `S3XmlError.is_retryable()`, `is_throttled()`, `is_not_found()`, `classify()`, `is_retryable_http_status()` (`408`, `429`, `500`, `502`, `503`, `504`), `is_retryable_aws_error_code()` (`SlowDown`, `RequestTimeout`, `InternalError`, `ServiceUnavailable`, `Throttling*`), `classify_aws_error()`, and `is_retryable_aws_response()`.
- **Amazon S3 Tables & Iceberg REST** — strict ARN parsing (`S3TableBucketArn.parse`), SigV4-signed `GetTable`, `ListNamespaces`, `ListTables`, and Iceberg REST `loadTable` request builders (with optional local endpoint overrides), plus zero-allocation `std.json.Cursor` response parsers (`parse_s3table_info_json`, `parse_s3tables_namespaces_json`, `parse_s3tables_list_tables_json`).
- **Multi-Cloud Object URIs** — translates `hf://` (datasets, models, spaces, `@revision`), `gs://` (OAuth bearer or S3-compatible HMAC SigV4), `az://` / `abfs://` / `abfss://` (SAS tokens, bearer tokens, `.dfs.` → `.blob.` host rewriting), and `r2://` (Cloudflare R2 with `region = "auto"` SigV4) into HTTPS URLs and auth headers (`resolve_cloud_uri`, `sign_cloud_sigv4`).
- **Pure Blood** — `caps: []`, pure-Blood `pkg/xml` dependency, no C dependencies, no unsafe code; unit + `verify.property` property-based test coverage.

> **Pre-alpha crypto note:** Blood's `std.crypto` primitives (`sha256`, `hmac_sha256`) are currently unaudited pre-alpha implementations — **not for production** security-critical workloads.

## Installation

Add `aws` to your Blood package (targets Blood `v0.0.25`):

```sh
blood pkg add --name aws github:adonm/blood-aws@v0.2.0
```

Or add the dependency directly in `package.blood`:

```blood
deps: [Dep { name: "aws", source: .Git { url: "https://github.com/adonm/blood-aws.git", tag: "v0.2.0" } }]
```

## Usage

### Sign an AWS S3 or REST API request with SigV4

```blood
let creds = aws.Credentials {
    access_key_id: "AKIAIOSFODNN7EXAMPLE"
    secret_access_key: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}
let signed = aws.sign_v4(
    aws.SigV4Request {
        method: "GET"
        service: "s3"
        aws_region: "us-east-1"
        host: "examplebucket.s3.amazonaws.com"
        path: "/test.txt"
        payload_sha256: aws.EMPTY_PAYLOAD_SHA256
        amz_date: aws.format_amz_date(1369353600)
        extra_headers: [("Range", "bytes=0-9")]
    },
    creds,
)
// Attach `signed.authorization`, `signed.x_amz_date`, `signed.x_amz_content_sha256` to your HTTP request.
```

### Generate a SigV4 Presigned URL (`presign_v4`)

```blood
let presigned = aws.presign_v4(
    aws.PresignV4Request {
        method: "GET"
        service: "s3"
        aws_region: "us-east-1"
        host: "examplebucket.s3.amazonaws.com"
        path: "/test.txt"
        amz_date: aws.format_amz_date(1369353600)
        expires_secs: 86400
    },
    creds,
)?
// presigned.url -> "https://examplebucket.s3.amazonaws.com/test.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&...&X-Amz-Signature=..."
```

### Typed S3 Requests, `PayloadHash`, `DeleteObjects` XML & Error Retryability

```blood
let cfg = aws.S3UrlConfig { aws_region: "us-west-2", path_style: false }

// Signed PutObject using UNSIGNED-PAYLOAD (or .Hashed(bytes) / .Prehashed(hex))
let put = aws.s3_put_object_request(
    "my-lake",
    "events/part-0.parquet",
    .Unsigned,
    cfg,
    "20261223T000000Z",
    creds,
    aws.S3PutObjectOptions { content_type: "application/vnd.apache.parquet" },
)

// Signed ListObjectsV2 request
let list_req = aws.s3_list_objects_v2_request(
    "my-lake",
    cfg,
    "20261223T000000Z",
    creds,
    aws.ListObjectsV2Options { prefix: "events/", delimiter: "/", max_keys: 500 },
)

// Batch DeleteObjects XML & S3 XML error retryability classification
let del_xml = aws.build_delete_objects_xml(["events/old-1.parquet", "events/old-2.parquet"], false)
let del_res = aws.parse_delete_objects_xml(delete_resp_body)
let xml_err = aws.parse_s3_error_xml(error_resp_body)?
if aws.is_retryable_aws_response(503, .Some(xml_err)) {
    // backoff & retry (handles 408/429/500/502/503/504, SlowDown, RequestTimeout, InternalError, ServiceUnavailable)
}
```

### Parse S3 URIs and `ListObjectsV2` / Multipart XML

```blood
let uri = aws.S3Uri.parse("s3://my-lake/events/part-0.parquet")?
let url = uri.to_http_url(aws.S3UrlConfig { aws_region: "us-west-2", path_style: false })

let listed = aws.parse_list_objects_v2_xml(response_body)
for obj in listed.objects {
    // obj.key, obj.size, obj.etag
}

let upload_id = aws.parse_initiate_multipart_upload_id(init_xml_body)?
let complete_xml = aws.build_complete_multipart_xml([(1, "\"etag1\""), (2, "\"etag2\"")])
```

### Query Amazon S3 Tables Control Plane & Iceberg REST

```blood
let arn = aws.S3TableBucketArn.parse("arn:aws:s3tables:us-west-2:123456789012:bucket/analytics-lake")?
let (url, signed) = aws.build_s3tables_get_table_request(
    arn,
    "sales",
    "orders",
    "20261223T000000Z",
    creds,
)
// After issuing GET `url` with `signed` headers:
let info = aws.parse_s3table_info_json(response_body)?
// info.metadata_location -> "s3://.../metadata/00009-abc.metadata.json"
```

### Resolve Multi-Cloud URIs (`hf://`, `gs://`, `az://`, `abfs://`, `abfss://`, `r2://`)

```blood
let cfg = aws.AuthConfig {
    hf_token: "hf_...",
    r2_account_id: "acct9876543210",
    ..aws.AuthConfig.default()
}
if aws.resolve_cloud_uri("hf://datasets/org/repo@v2.1/train/0000.parquet", cfg) is .Some(hf) {
    // hf.url         -> "https://huggingface.co/datasets/org/repo/resolve/v2.1/train/0000.parquet"
    // hf.auth_header -> .Some("Bearer hf_...")
}
if aws.resolve_cloud_uri("r2://warehouse/iceberg/v1.metadata.json", cfg) is .Some(r2) {
    let signed = aws.sign_cloud_sigv4(r2, "GET", "20261223T000000Z", r2_creds)
}
```

## Public API (`namespace aws`)

| Area | Symbols |
|---|---|
| **Errors & Retry** | `Error` (`InvalidArn`, `InvalidUri`, `InvalidResponse`, `MissingCredentials`, `InvalidRequest`), `Error.message`, `S3XmlError`, `AwsErrorKind`, `parse_s3_error_xml`, `is_retryable_http_status`, `is_retryable_aws_error_code`, `classify_aws_error`, `is_retryable_aws_response` |
| **SigV4 & Presign** | `Credentials`, `S3Secret`, `PayloadHash`, `SigV4Request`, `SignedHeaders`, `PresignV4Request`, `PresignedUrl`, `EMPTY_PAYLOAD_SHA256`, `UNSIGNED_PAYLOAD`, `MAX_PRESIGN_EXPIRES_SECS`, `sign_v4`, `presign_v4`, `format_amz_date`, `aws_uri_encode`, `sha256_hex`, `hex_lower_32` |
| **S3 Builders & XML** | `S3Uri`, `S3Uri.parse`, `S3Uri.to_http_url`, `S3UrlConfig`, `SignedS3Request`, `S3GetObjectOptions`, `S3PutObjectOptions`, `ListObjectsV2Options`, `s3_get_object_request`, `s3_head_object_request`, `s3_put_object_request`, `s3_delete_object_request`, `s3_list_objects_v2_request`, `s3_presign_object_url`, `S3ListedObject`, `ListObjectsV2Result`, `parse_list_objects_v2_xml`, `S3DeletedObject`, `S3DeleteError`, `DeleteObjectsResult`, `build_delete_objects_xml`, `parse_delete_objects_xml`, `parse_initiate_multipart_upload_id`, `build_complete_multipart_xml` |
| **S3 Tables** | `S3TableBucketArn`, `S3TableBucketArn.parse`, `S3TableBucketArn.control_host`, `S3TablesEndpoint`, `S3TableInfo`, `S3TableSummary`, `build_s3tables_get_table_request`, `build_s3tables_get_table_request_with_endpoint`, `build_s3tables_iceberg_load_table_request`, `build_s3tables_list_namespaces_request`, `build_s3tables_list_tables_request`, `parse_s3table_info_json`, `parse_s3tables_namespaces_json`, `parse_s3tables_list_tables_json` |
| **Multi-Cloud** | `AuthConfig`, `AuthConfig.default`, `ResolvedCloudUrl`, `bearer_auth_header`, `parse_cloud_scheme`, `resolve_cloud_uri`, `sign_cloud_sigv4` |

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint aws
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).

# LocalStack

LocalStack is a cloud service emulator that runs AWS APIs (S3, SQS, SNS, Lambda, DynamoDB, Kinesis, IAM, Step Functions, EventBridge, and dozens more) inside a single Docker container. You can develop and test AWS-dependent code on a laptop or in CI without touching a real account, paying for resources, or waiting on slow provisioning.

## Why teams adopt it

Most cloud-native services lean on managed AWS primitives, and testing them usually means one of three bad options. Mocking the SDK is fast but drifts from real API behavior. Shared dev accounts are slow and flaky, and tests step on each other. Per-developer accounts cost money and invite IAM sprawl. LocalStack sits in between. It speaks the real AWS wire protocol on `localhost:4566`, so your unmodified SDK clients, AWS CLI, Terraform, CDK, Pulumi or Serverless Framework code just needs its endpoint pointed at it.

Typical adoption triggers:
- **Integration tests in CI.** Spin up S3 + SQS + DynamoDB per test run and tear them down after. Tests are hermetic and parallel-safe, with no cloud credentials in CI.
- **Fast inner-loop development.** Iterate on a Lambda → SQS → DynamoDB pipeline in seconds, without a deploy-to-dev cycle.
- **IaC validation.** Run `terraform apply` or `cdk deploy` against LocalStack to catch wiring errors (wrong ARNs, missing permissions, bad event source mappings) before they reach a real account.
- **Event-driven architecture testing.** Exercise fan-out (SNS → SQS), EventBridge rules, Kinesis consumers and Step Functions state machines end to end.
- **Onboarding and demos.** New engineers get a working "cloud" with `docker compose up`.

It pairs naturally with **Testcontainers**, which has a first-class LocalStack module. Each test suite gets its own disposable instance.

**Licensing note:** LocalStack has historically shipped a free Community edition and paid tiers (Pro/Team/Enterprise). The paid tiers add services such as RDS, ECS/EKS, Cognito, IAM policy enforcement, persistence and Cloud Pods. In 2026 LocalStack moved toward a single unified image that requires a (free-tier-available) account auth token. Check the current terms before you standardize on it, especially for CI use in a commercial org.

## Basic usage

**1. Start LocalStack and use the AWS CLI against it**

```bash
# Option A: the localstack CLI (pip install localstack, or brew install localstack/tap/localstack-cli)
export LOCALSTACK_AUTH_TOKEN=...       # if your edition/version requires it
localstack start -d
localstack status services

# Option B: plain Docker
docker run -d --name localstack -p 4566:4566 \
  -e LOCALSTACK_AUTH_TOKEN \
  -v /var/run/docker.sock:/var/run/docker.sock \
  localstack/localstack

# awslocal is a thin wrapper that sets --endpoint-url and dummy creds for you
pip install awscli-local
awslocal s3 mb s3://uploads
awslocal s3 cp ./report.csv s3://uploads/
awslocal sqs create-queue --queue-name jobs
awslocal sqs send-message --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/jobs \
  --message-body '{"id": 42}'
```

The default account ID is `000000000000` and the default region is `us-east-1`. Any non-empty access key and secret (e.g. `test`/`test`) works.

**2. Point application code at LocalStack (Python / boto3)**

```python
import os, boto3

endpoint = os.getenv("AWS_ENDPOINT_URL")  # e.g. http://localhost:4566 in dev/CI, unset in prod

s3 = boto3.client("s3", endpoint_url=endpoint, region_name="us-east-1")
s3.put_object(Bucket="uploads", Key="hello.txt", Body=b"hi")
print(s3.list_objects_v2(Bucket="uploads")["Contents"][0]["Key"])
```

Modern AWS SDKs and the CLI honor the `AWS_ENDPOINT_URL` environment variable (and per-service variants like `AWS_ENDPOINT_URL_S3`) natively. Often you can set one env var and change no code at all.

**3. Hermetic integration tests with Testcontainers**

```python
# pip install "testcontainers[localstack]" boto3 pytest
import boto3, pytest
from testcontainers.localstack import LocalStackContainer

@pytest.fixture(scope="session")
def localstack():
    with LocalStackContainer(image="localstack/localstack:4") \
            .with_services("s3", "sqs", "dynamodb") as ls:
        yield ls.get_url()

def test_order_is_enqueued(localstack):
    sqs = boto3.client("sqs", endpoint_url=localstack, region_name="us-east-1",
                       aws_access_key_id="test", aws_secret_access_key="test")
    url = sqs.create_queue(QueueName="orders")["QueueUrl"]
    sqs.send_message(QueueUrl=url, MessageBody="order-1")
    msgs = sqs.receive_message(QueueUrl=url, WaitTimeSeconds=1)["Messages"]
    assert msgs[0]["Body"] == "order-1"
```

**Bonus: Terraform against LocalStack.** `tflocal` (`pip install terraform-local`) wraps Terraform and injects provider endpoint overrides. You can then run `tflocal init && tflocal apply` on the same modules you ship to prod.

**Seeding state at startup:** put shell scripts in `/etc/localstack/init/ready.d/` (mount a volume). They run once services are up, which is a handy place to create buckets, queues and tables for every dev.

## Pitfalls and things to watch out for

- **It's an emulator, not AWS.** Parity is good for common paths but not perfect. Edge cases in error codes, pagination, eventual consistency, throttling, service limits and newer API features may differ or be missing. Treat LocalStack tests as a fast first gate and keep a thinner suite of smoke tests that run against a real account.
- **IAM is permissive by default.** Unless you enable policy enforcement (`ENFORCE_IAM=1`, a paid feature), every call is allowed. A green test run says nothing about whether your IAM policies are correct. Over-broad and missing permissions both slip through.
- **Lambda needs Docker access.** Lambda functions run in separate containers, so LocalStack needs the Docker socket mounted. Docker-in-Docker CI runners, rootless Docker and some Kubernetes-based CI setups need extra configuration. The first invocation is slow while the runtime image pulls.
- **Hostnames and networking.** From inside other containers, `localhost:4566` won't resolve to LocalStack. Use the compose service name or `localhost.localstack.cloud`, which LocalStack's DNS resolves for you. S3 virtual-host-style URLs (`bucket.s3...`) and SQS queue URLs embed hostnames, so a mismatch shows up as confusing connection errors. Setting `forcePathStyle`/`s3ForcePathStyle` in the client avoids most S3 issues.
- **Ephemeral by default.** All state vanishes when the container stops. Persistence (`PERSISTENCE=1`) and Cloud Pods snapshots are tier-dependent. Design tests to create their own fixtures rather than relying on a long-lived instance.
- **Don't let endpoint overrides leak into prod.** Gate `AWS_ENDPOINT_URL` and dummy credentials strictly by environment. A stray override in a shared config file or container image is an easy, silent misconfiguration.
- **Pin the image version.** `localstack/localstack:latest` moves fast, and behavior changes between releases can break CI unexpectedly. Pin a major/minor tag and upgrade deliberately.
- **Resource footprint.** Running many services, plus Lambda containers, plus heavy emulations (OpenSearch, RDS) can use multiple GB of RAM. Enable only the services you need via `SERVICES=s3,sqs,dynamodb` or the Testcontainers equivalent.
- **Licensing and auth tokens in CI.** If your version requires `LOCALSTACK_AUTH_TOKEN`, manage it as a CI secret. Forks and external-contributor PRs won't have it, so plan for that in open-source repos.

## When *not* to reach for it

If your code touches one service through a thin interface, an in-process fake (e.g. `moto` for Python, or your own adapter interface) is lighter and faster. LocalStack earns its keep when several AWS services interact, when you're testing IaC, or when you want one emulator shared across languages and tools.

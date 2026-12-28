# AGENTS.md

CDK (Python) demo of an S3 -> Lambda -> Glue crawler -> EventBridge -> Lambda pipeline, with tables in the Glue Data Catalog for Athena/QuickSight. Stack: `aws-cdk-lib` 2.277.0, Lambda runtime Python 3.13. The walkthrough is the Spanish blog post in `README.md`.

## Commands

Run from `first-steps-analytics/`:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cdk synth      # needs the CDK CLI: npm install -g aws-cdk
cdk deploy     # creates real AWS resources (S3, Lambda, Glue, IAM, EventBridge)
```

## Gotchas

- `cdk.out/` is committed. `cdk synth` rewrites it, so do not include it in a change that is not about the stack.
- `tests/unit/` is the unmodified CDK template: it imports a module that does not exist, so `pytest` fails at collection. There is no working test suite.
- `aws-cdk.aws-glue-alpha` is pinned to `2.274.0a0` (alpha packages version separately from `aws-cdk-lib`). `aws_glue_alpha.Database` and `DataFormat` print deprecation warnings on synth; they still work.
- The crawler IAM role name `CrawlerDemoCDK` is hardcoded, so only one copy of the stack fits per account.
- Lambda handlers use only the stdlib and the runtime's `boto3`.

## Map

- `first-steps-analytics/first_steps_analytics/first_steps_analytics_stack.py`: the whole stack.
- `first-steps-analytics/lambdas/`: one folder per Lambda (`process_new_file`, `post_crawler`).
- `imagen/`: images used by the README.

## Boundaries

- Always: run `cdk synth` after changing the stack or a Lambda.
- Ask first: `cdk deploy`, adding a dependency, changing the Lambda runtime.
- Never: commit account IDs, bucket names or credentials; hand-edit `cdk.out/`.

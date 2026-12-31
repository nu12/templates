# Run scan (trivy)

Run security scan (trivy)

## Usage example

```
jobs:
  job-name:
    runs-on: <runner>
    steps:
    - uses: actions/scan/trivy/v1@main
      with:
        trivy-args: .
        trivy-command: fs

```

## Inputs

|Name|Description|Required|Default value|
|---|---|---|---|
|trivy-args|Trivy arguments|false|.|
|trivy-command|Trivy command (image, fs, etc)|false|fs|


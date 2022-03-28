To regenerate the API download the 4.2.0 jar and run:

`java -jar openapi-generator-cli.jar generate -i openapi.json -g go -o ./pkg/cd4pe -c config.yaml`

Note: Manual updates have been made to `api_default.go` and `client.go` to mitigate gosec violations. Regenerating the code may overwrite these changes and they will have to be manually reverted


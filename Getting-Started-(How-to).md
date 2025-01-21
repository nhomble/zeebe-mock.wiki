# Getting your images in order

1. Pick your version of [zeebe-mock](https://hub.docker.com/r/hombro/zeebe-mock)
2. Pick your version of [zeebe-mock-wiremock](https://hub.docker.com/r/hombro/zeebe-mock-wiremock)

**NOTE** the `zeebe-mock-wiremock` is the official [wiremock image](https://hub.docker.com/r/wiremock/wiremock) with the `zeebe-mock` custom extensions built in for convenience.

# Defining your zeebemock stubs

1. Add your `__files` and `mappings` directories (vanilla wiremock configuration)
2. Checkout the reference docs for the activate job schema and output schemas
3. add `zeebemock.enabled=true` into the stub metadata
3. add `zeebemock.jobType=<THE_JOB_TYPE>` into the stub metadata

# Configuring the zeebe-mock worker

1. define the environment variable `ZEEBEMOCK_WIREMOCKURI` pointing to the `zeebe-mock wiremock` instance

# Examples

- [docker-compose with latest versions of images](https://github.com/nhomble/zeebe-mock/blob/main/local/docker-compose.latest-images.yaml)
- [example zeebe-mock wiremock mappings](https://github.com/nhomble/zeebe-mock/tree/main/local/wiremock/mappings)
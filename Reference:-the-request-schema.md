On every invocation of the zeebe-mock worker, the [ActivatedJobResponse](https://docs.camunda.io/docs/apis-tools/zeebe-api/gateway-service/#output-activatejobsresponse) (single item) is forwarded to `${CONFIGURED_WIREMOCK_URL}/${WORKER_JOB_TYPE} POST`. Specifically, the output from [toJson()](https://javadoc.io/doc/io.camunda/zeebe-client-java/8.0.0/io/camunda/zeebe/client/api/response/ActivatedJob.html) from the incoming [ActivatedJob](https://javadoc.io/doc/io.camunda/zeebe-client-java/8.0.0/io/camunda/zeebe/client/api/response/ActivatedJob.html) object is forwarded. 

With the [zeebe-mock-wiremock-extension](https://github.com/nhomble/zeebe-mock/tree/main/zeebe-mock-wiremock-extension) the stub mapping request matcher is done for you!

# Usage in templating

This means the `ActivatedJob` data is available as any other `request.body` template variable in a normal wiremock. For example:

```json
  "serveEventListeners": [
    {
      "name": "zeebemock/create-process-instance",
      "requestPhases": [
        "BEFORE_RESPONSE_SENT"
      ],
      "parameters": {
        "bpmnProcessId": "ChildEventsParent",
        "variables": {
          "id": "{{ jsonPath request.body '$.variablesAsMap.id' }}"
        }
      }
    }
  ],
```

Notice how we can pull the `.id` field out of the process instance context and use that in our `serveEventListener`.
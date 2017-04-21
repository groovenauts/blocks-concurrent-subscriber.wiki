1. Create `config.json` like this:
    ```json
    {
      "datasource": "root:@/blocks_subscriber_example1",
      "subscriptions": [
        {
          "pipeline": "dummy-pipeline",
          "subscription": "projects/proj-dummy-999/subscriptions/pipeline-progress-subscription"
        }
      ],
      "interval": 10,
      "log-level": "debug"
    }
    ```
2. Build
    ```bash
    $ go build
    ```
3. Run
    ```bash
    $ ./blocks-concurrent-subscriber -c config.json
    ```
4. Publish message in another terminal
    ```bash
    $ gcloud beta pubsub topics publish projects/proj-dummy-999/topics/pipeline-progress-topic "" --attribute='job_message_id=msgId1,level=info,completed=true,progress=7'
    ```



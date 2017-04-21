1. Create database in mysql
    ```
    mysql> create database blocks_subscriber_example1
    ```
1. Run migration
    ```bash
    $ mysql -u root < migrations/up.sql
    ```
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
1. Build
    ```bash
    $ go build
    ```
1. Run
    ```bash
    $ ./blocks-concurrent-subscriber -c config.json
    ```
1. Publish message in another terminal
    ```bash
    $ gcloud beta pubsub topics publish projects/proj-dummy-999/topics/pipeline-progress-topic "" --attribute='job_message_id=msgId1,level=info,completed=true,progress=7'
    ```
1. Check `pipeline_job_logs`
    ```
    $ mysql -u root blocks_subscriber_example1 -e "select * from pipeline_job_logs"     
    +----+----------------+----------------+---------------------+----------+-----------+-----------+-------------+
    | id | pipeline       | job_message_id | publish_time        | progress | completed | log_level | log_message |
    +----+----------------+----------------+---------------------+----------+-----------+-----------+-------------+
    |  1 | dummy-pipeline | msgId1         | 2017-04-21 03:14:49 |        7 |         1 | info      |             |
    |  2 | dummy-pipeline | msgId1         | 2017-04-21 03:15:13 |        7 |         1 | info      |             |
    |  3 | dummy-pipeline | msgId1         | 2017-04-21 03:28:08 |        7 |         1 | info      |             |
    |  4 | dummy-pipeline | msgId1         | 2017-04-21 03:28:25 |        7 |         1 | info      |             |
    +----+----------------+----------------+---------------------+----------+-----------+-----------+-------------+
    ```


1. Create and activate a virtual environment
2. Install Python requirements

    ```shell
    pip install -r requirements.txt
    ```
    

3. Start RabbitMQ and MongoDB in Docker containers

    ```shell
    ./bin/containers.sh start
    ```

4. Start the API

    ```shell
    ./bin/rift.sh start
    ```

5. Start the Celery workers

    ```shell
    ./bin/rift-worker.sh start
    ```

Voici un fichier de configuration type :

```
srt {
  worker_threads 4;
  worker_connections 200;

  log_file /var/log/sls.log;
  log_level info;

  stat_post_url http://localhost:8080/sls/stat;
  stat_post_interval 5;

  record_hls_path_prefix /var/hls;

  server {
    listen 1936;
    backlog 100;
    latency 20;

    domain_publisher publish push;
    domain_player play pull;
    idle_streams_timeout 10;

    on_event_url http://localhost:8080/sls/on_event;

    app {
      app_publisher live;
      app_player live;

      record_hls off;
      record_hls_segment_duration 10;

      relay {
        type pull;
        mode loop;
        reconnect_interval 5;
        idle_streams_timeout 10;
        upstreams localhost:8080/?streamid=play/live;
      }
    }
  }
}
```
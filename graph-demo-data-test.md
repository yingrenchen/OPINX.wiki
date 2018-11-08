# 匯入Elastic Graph demo data

## elastic 提供2個範例分別為movie_recommendations 與apache_logs_security_analysis
## 必要相關套件
 * [Elasticsearch 5.04] (https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)
 * [Kibana 5.0] (https://www.elastic.co/guide/en/kibana/current/install.html)
 * [Logstash 5.4] (https://www.elastic.co/guide/en/logstash/current/installing-logstash.html#package-repositories)
 * [X-Pack 5.4] (https://www.elastic.co/cn/downloads/x-pack)
 * [Filebeat 5.0] (https://www.elastic.co/guide/en/beats/filebeat/current/setup-repositories.html)
 * Python 3.x

## movie_recommendations 範例
### Using Graph to Analyze Movie Ratings to Produce Recommendations
 * 使用requirements.txt建立環境
```
    pip3 install -r requirements.txt
```
 * 透過download_data.py下載raw data
```
    python download_data.py
```
 * 執行index_users.py整理raw data並將資料匯入至elasticsearch內(index_user.py中讀取的mapping檔案名稱須修正為movie_lens.json)
```
    python index_user.py
```
 * 透過Kibana查看結果
   * 開啟http://localhost:5601進入Kibana(elastic/changeme)
   * 點選Management->Index Patterns->Create New->輸入movie_lens_users->確認Index contains time-based events沒被選取->Create
   * 點選Graph->選取movie_lens_users->點選(+)增加liked欄位->輸入Rocky->Search即可看到結果
   * 進入settings->選擇是否勾選Significant Links會看到不同的結果表示


## apache_logs_security_analysis範例
### Using Graph to explore attacks and potential points of compromise in Apache web logs
* 使用requirements.txt建立環境
```   
    pip3 install -r requirements.txt
```
 * 透過download_data.py下載raw data
```   
    python3 download_data.py
```
* 安裝Elasticsearch plugin
```
    /usr/share/elasticsearch/bin/elasticsearch-plugin install ingest-user-agent
    /usr/share/elasticsearch/bin/elasticsearch-plugin install ingest-geoip
```
* 設定Elasticsearch ingest pipline
```
    curl -XPUT -H 'Content-Type: application/json' 'localhost:9200/_ingest/pipeline/secrepo_pipeline' -d @secrepo_pipeline.json -u elastic:changeme
```
* 複製secrepo.json與filebeat.yml到Filebeat目錄下
```
    cp secrepo.json /etc/filebeat/secrepo.json
    cp filebeat_secrepo.yml /etc/filebeat/filebeat_secrepo.yml
```
* 啟動Filebeat將log透過Logstash送到Elasticsearch內建立index
```
  cd /etc/filebeat
  ./filebeat -e -c filebeat_secrepo.yml -E filebeat.prospectors.0.paths.0="download_data.py下載後儲存的位子/access*" -E output.elasticsearch.username=elastic -E output.elasticsearch.password=changeme
```
 * 透過Kibana查看結果
   * 開啟http://localhost:5601進入Kibana(elastic/changeme)
   * 點選Management->Index Patterns->Create New->輸入secrepo->選擇@timestamp做為Time-field名稱->Create
   * 點選Graph->選取secrepo->點選(+)增加url.parts,url,params,src欄位->輸入"%255c","%2e%2e/","wordpress","select AND from","71.19.248.47"->Search即可看到結果
### 一、目的：
###### 搜索服务底层平台服务化：分词插件集成，词库自动更新服务，新词发现等核心业务支持能力及Head/Kibana等周边工具环境+监控服务生态。

### 二、环境准备：
###### 2.1、软件部分：
| 软件名称   |      版本号  | 软件作用    |  获取方式 |
|----------|:-------------|:-------------|:------|
| ElasticSearch |  V6.3.2 | 提供搜索服务底层平台 |https://www.elastic.co/downloads/elasticsearch |
| Ansj |    V6.3.2   | 提供中文分词及词库更新服务  | https://github.com/NLPchina/elasticsearch-analysis-ansj |
| Head | V6.0/Master | 提供ES Web界面可视化数据操作工具，需要nodejs环境，自理.  |https://github.com/mobz/elasticsearch-head | 
| Kibana | V6.3.2 | 提供ES Web端服务管理及数据透视管理工具  |https://www.elastic.co/guide/cn/kibana/ |

##### 2.2, 服务器部分：
| 服务器名称   |     操作系统版本  | 目录划分   |
|----------|:-------------|:-------------|
| server1 |  Mac | 服务根目录： ${whoami}/software |


### 三、服务安装：
##### 3.1, 安装ElasticSearch：
```
>>tar zxvf elasticsearch-6.3.2.tar.gz && cd elasticsearch-6.3.2  #解压安装报
>>bin/elasticsearch        #启动ES服务
```
###### 打开浏览器，输入：http://server1:9200 查看是否可打开如下ES配置界面：
```
{
  "name" : "u7HWZVL",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "SqUyD0SST5eVTLE2NamNUw",
  "version" : {
    "number" : "6.3.2",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "053779d",
    "build_date" : "2018-07-20T05:20:23.451332Z",
    "build_snapshot" : false,
    "lucene_version" : "7.3.1",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}
```
##### 3.2, 安装Ansj分词器：
```
>>sudo ./bin/elasticsearch-plugin install https://github.com/NLPchina/elasticsearch-analysis-ansj/releases/download/v6.3.2/elasticsearch-analysis-ansj-6.3.2.0-release.zip #在线安装分词器
>>bin/elasticsearch       #启动ES服务
```
###### 查看控制台是否已加载对应的分词器，代码示例如下：
```
[2018-08-14T10:45:14,556][INFO ][o.e.p.PluginsService     ] [u7HWZVL] loaded plugin [elasticsearch-analysis-ansj]
[2018-08-14T10:45:15,913][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer tokenizer named : base_ansj
[2018-08-14T10:45:15,913][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer tokenizer named : index_ansj
[2018-08-14T10:45:15,913][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer tokenizer named : query_ansj
[2018-08-14T10:45:15,913][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer tokenizer named : dic_ansj
[2018-08-14T10:45:15,913][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer tokenizer named : nlp_ansj
[2018-08-14T10:45:15,941][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer provider named : base_ansj
[2018-08-14T10:45:15,941][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer provider named : index_ansj
[2018-08-14T10:45:15,941][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer provider named : query_ansj
[2018-08-14T10:45:15,942][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer provider named : dic_ansj
[2018-08-14T10:45:15,942][INFO ][o.a.e.p.AnalysisAnsjPlugin] regedit analyzer provider named : nlp_ansj
```
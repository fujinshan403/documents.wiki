### 一、目的：
###### 搜索服务底层平台服务化：分词插件集成，词库自动更新服务，新词发现等核心业务支持能力及Head/Kibana等周边工具环境+监控服务生态。

### 二、环境准备：
###### A、软件部分：
| 软件名称   |      版本号  | 软件作用    |  获取方式 |
|----------|:-------------|:-------------|:------|
| ElasticSearch |  V6.3.2 | 提供搜索服务底层平台 |https://www.elastic.co/downloads/elasticsearch |
| Ansj |    V6.3.2   | 提供中文分词及词库更新服务  | https://github.com/NLPchina/elasticsearch-analysis-ansj |
| Head | V6.0/Master | 提供ES Web界面可视化数据操作工具，需要nodejs环境，自理.  |https://github.com/mobz/elasticsearch-head | 
| Kibana | V6.3.2 | 提供ES Web端服务管理及数据透视管理工具  |https://www.elastic.co/guide/cn/kibana/ |

##### B, 服务器部分：
| 服务器名称   |     操作系统版本  | 目录划分   |
|----------|:-------------|:-------------|
| server1 |  Mac | 服务根目录： ${whoami}/software |


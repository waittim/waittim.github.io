# How to Get Information from an IP Address?

Note - geoip2 module introduction

> A short tutorial on looking up IP geolocation with MaxMind GeoLite2 and the Python geoip2 library.

- Canonical: https://www.zekun.blog/2020/07/20/get-ip-info/
- Published: 2020-07-20
- Author: Zekun Wang
- Tags: Tutorial, Python

The process of getting IP address information is based on [GeoIP2 Databases](https://www.maxmind.com/en/geoip2-databases). I used the [MaxMind GeoIP2 Python API](https://geoip2.readthedocs.io/en/latest/) for IP information queries. The GitHub page for the API is [GeoIP2-python](https://github.com/maxmind/GeoIP2-python).

You need to download [GeoLite2-City.mmdb from MaxMind](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) as the data source and install the **geoip2** module before you can use it. MaxMind requires a free account; place the downloaded file next to your script (or update the path in the examples below).

For complete information, see [MaxMind - GeoLite2 Free Geolocation Data](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data).

### Installation


```python
!pip install geoip2

# For Chinese users, you can choose the Tsinghua mirror

#!pip install -i https://pypi.tuna.tsinghua.edu.cn/simple geoip2
```

### Usage

First, we should import the geoip2 module.
We are using the downloaded free data, so please import *geoip2.database*.


```python
import geoip2.database
```


```python
ip = '129.59.93.0' # The IP of Vanderbilt University

reader = geoip2.database.Reader('GeoLite2-City.mmdb')
response = reader.city(ip)
reader.close()
```

All of the results are stored in *response*.


```python
response
```

```python
    geoip2.models.City({'city': {'geoname_id': 4644585, 'names': {'de': 'Nashville', 'en': 'Nashville', 'es': 'Nashville', 'fr': 'Nashville', 'ja': 'ナッシュビル', 'pt-BR': 'Nashville', 'ru': 'Нашвилл', 'zh-CN': '纳什维尔'}}, 'continent': {'code': 'NA', 'geoname_id': 6255149, 'names': {'de': 'Nordamerika', 'en': 'North America', 'es': 'Norteamérica', 'fr': 'Amérique du Nord', 'ja': '北アメリカ', 'pt-BR': 'América do Norte', 'ru': 'Северная Америка', 'zh-CN': '北美洲'}}, 'country': {'geoname_id': 6252001, 'iso_code': 'US', 'names': {'de': 'USA', 'en': 'United States', 'es': 'Estados Unidos', 'fr': 'États-Unis', 'ja': 'アメリカ合衆国', 'pt-BR': 'Estados Unidos', 'ru': 'США', 'zh-CN': '美国'}}, 'location': {'accuracy_radius': 20, 'latitude': 36.066, 'longitude': -86.9659, 'metro_code': 659, 'time_zone': 'America/Chicago'}, 'postal': {'code': '37221'}, 'registered_country': {'geoname_id': 6252001, 'iso_code': 'US', 'names': {'de': 'USA', 'en': 'United States', 'es': 'Estados Unidos', 'fr': 'États-Unis', 'ja': 'アメリカ合衆国', 'pt-BR': 'Estados Unidos', 'ru': 'США', 'zh-CN': '美国'}}, 'subdivisions': [{'geoname_id': 4662168, 'iso_code': 'TN', 'names': {'en': 'Tennessee', 'es': 'Tennessee', 'fr': 'Tennessee', 'ja': 'テネシー州', 'pt-BR': 'Tenessi', 'ru': 'Теннесси', 'zh-CN': '田纳西州'}}], 'traits': {'ip_address': '129.59.93.0', 'prefix_len': 20}}, ['en'])
```


Let me reformat it to make it easier to understand.

```python
{'city':
    {'geoname_id': 4644585,
     'names': {'de': 'Nashville', 'en': 'Nashville', 'es': 'Nashville', 'fr': 'Nashville', 'ja': 'ナッシュビル', 'pt-BR': 'Nashville', 'ru': 'Нашвилл', 'zh-CN': '纳什维尔'}
     },
 'continent':
    {'code': 'NA',
     'geoname_id': 6255149,
     'names': {'de': 'Nordamerika', 'en': 'North America', 'es': 'Norteamérica', 'fr': 'Amérique du Nord', 'ja': '北アメリカ', 'pt-BR': 'América do Norte', 'ru': 'Северная Америка', 'zh-CN': '北美洲'}
     },
 'country':
    {'geoname_id': 6252001,
     'iso_code': 'US',
     'names': {'de': 'USA', 'en': 'United States', 'es': 'Estados Unidos', 'fr': 'États-Unis', 'ja': 'アメリカ合衆国', 'pt-BR': 'Estados Unidos', 'ru': 'США', 'zh-CN': '美国'}
     },
 'location':
    {'accuracy_radius': 20,
     'latitude': 36.066,
     'longitude': -86.9659,
     'metro_code': 659,
     'time_zone': 'America/Chicago'
     },
 'postal':
    {'code': '37221'},
 'registered_country':
    {'geoname_id': 6252001,
     'iso_code': 'US',
     'names': {'de': 'USA', 'en': 'United States', 'es': 'Estados Unidos', 'fr': 'États-Unis', 'ja': 'アメリカ合衆国', 'pt-BR': 'Estados Unidos', 'ru': 'США', 'zh-CN': '美国'}
     },
 'subdivisions':
    [{'geoname_id': 4662168,
      'iso_code': 'TN',
      'names': {'en': 'Tennessee', 'es': 'Tennessee', 'fr': 'Tennessee', 'ja': 'テネシー州', 'pt-BR': 'Tenessi', 'ru': 'Теннесси', 'zh-CN': '田纳西州'}
      }],
 'traits': {'ip_address': '129.59.93.0', 'prefix_len': 20}
},
['en']
```



Here are some examples of how to use the *response*:


```python
response.country.iso_code
#'US'
```



```python
response.country.name
#'United States'
```



```python
response.country.names['zh-CN']
#'美国'
```



```python
response.subdivisions.most_specific.name
#'Tennessee'
```



```python
response.subdivisions.most_specific.iso_code
#'TN'
```



```python
response.city.name
#'Nashville'
```



```python
response.postal.code
#'37221'
```



```python
response.location.latitude
#36.066
```



```python
response.location.longitude
#-86.9659
```



```python
response.traits.network
#IPv4Network('129.59.80.0/20')
```

With this method, you can convert IP address information into actual addresses, latitude and longitude, and other information for exploratory data analysis or modeling.


## Related

- [K-Means-Based Anomalous Email Detection in PySpark](https://www.zekun.blog/2021/05/05/kmeans-anomaly-detection/index.md): Detect anomalous emails with MinHash and K-Means in PySpark, demonstrated in a Colab-friendly workflow.
- [WearMask - Face Mask Detection Project Details](https://www.zekun.blog/2020/12/01/mask-detection-report/index.md): Project details behind WearMask, a low-cost local face mask detection setup for small businesses and public spaces.
- [Super-Fast In-Browser Face Mask Detection](https://www.zekun.blog/2020/11/27/mask-detection/index.md): WearMask: a super-fast in-browser face mask detector that runs locally with NCNN and WebAssembly.

Older: [COVID-19 Data Exploration (Early 2020)](https://www.zekun.blog/2020/03/19/COVID-19-EDA/index.md)
Newer: [Darknet to Keras - Model Transformation](https://www.zekun.blog/2020/10/25/darknet2keras/index.md)

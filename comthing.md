阅读-阅读&翻译
* 网页阅读+ 全文双语对照翻译[ImTranslator](https://imtranslator.net/)
* 网页阅读+ 全文翻译
* 网页阅读+ 选择翻译[ImTranslator](https://imtranslator.net/)
* 本地pdf阅读+ 全文双语对照翻译
* 本地pdf阅读+全文翻译
* 本地pdf阅读+选择翻译 [CopyTranslator](https://github.com/CopyTranslator/CopyTranslator)
* 本地word阅读+ 全文双语对照翻译 [使用google翻译将docx文件翻译为双语对照_m0_57533600的博客](https://blog.csdn.net/m0_57533600/article/details/119933355) python+python-docx库+[pygtrans](https://github.com/foyoux/pygtrans)库
* 本地word阅读+ 全文翻译
* 本地word阅读+ 选择翻译
* plus 网络平台翻译API
** 百度翻译api [百度翻译开放平台](https://api.fanyi.baidu.com/) 建立账号http://api.fanyi.baidu.com/api/trans/product/index，【自己没有软件，不需要填ip地址】获得id和secret key, 开通通用翻译 
** 谷歌翻译api 未搞定
------------------
```
import requests

from bs4 import BeautifulSoup

root_url="https://www.xbiquge.so/book/2661/" #http://www.89wxw.com/read/618/   原来的打不开了

kv={'user-agent':'Mozilla/5.0'}

data=[]

r=requests.get(root_url,headers=kv) # headers 不是head

import chardet

encoding = chardet.detect(r.content)['encoding'] #r.encoding="gbr" #gbk要加引号

html=r.text

soup=BeautifulSoup(html, 'lxml')

for dd in soup.find_all("dd"):

    link=dd.find("a")

    if not link:

        continue

    data.append(("https://www.xbiquge.so%s"%link["href"],link.get_text()))

for i in data:

    title=i[1]

    url=i[0]

    rr=requests.get(url)

    rr.encoding=rr.apparent_encoding

    soupp=BeautifulSoup(rr.text,"lxml")

    content=soupp.find("div",id="content").get_text()

    with open("C://work/novel/%s.txt"%title,"w") as f:

        f.write(content)
```



------------------
* python 网络爬虫
# 这一版解决了乱码问题  https://cloud.tencent.com/developer/article/1015619
# 并且能够找到合适的url
import requests

from bs4 import BeautifulSoup

root_url="https://www.xbiquge.so/book/2661/1472750.html" #http://www.89wxw.com/read/618/   原来的打不开了

kv={'user-agent':'Mozilla/5.0'}

data=[]

r=requests.get(root_url,headers=kv) # headers 不是head

import chardet

encoding = chardet.detect(r.content)['encoding'] #r.encoding="gbr" #gbk要加引号

html=r.text

# soup=BeautifulSoup(html,"html.parser")

bf = BeautifulSoup(html, 'lxml')

texts = bf.find('div', id='content')

content = texts.text.strip().split('\xa0'*4)

print(content)
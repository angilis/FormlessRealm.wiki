AI助手
- ChatGPT

AI制图
- Midjourney

编曲
- 去除vocal 人声 [The Ultimate Vocal Remover Application](https://ultimatevocalremover.com/)
- FLStudio
- BPM detect [Account Settings | Samplab](https://samplab.com/account/settings)
- MP3→MIDI [AI-powered audio to midi converter | AI-MIDI](https://ai-midi.com/)
- 人声→MIDI [Basic Pitch: An open source MIDI converter from Spotify - Demo](https://basicpitch.spotify.com/)
- 初级教程 [Get started | Learning Music](https://learningmusic.ableton.com/index.html?utm_source=homescreen)

视听处理
- PS
- Audition
- Premier

设计制作
- https://www.figma.com/

3D建模(打印)
- Blender

编程
- R & RStudio
- - topic modeling
- - meta-analysis
- Python & 
  * Python 库 [Archived: Python Extension Packages for Windows - Christoph Gohlke](https://www.lfd.uci.edu/~gohlke/pythonlibs/#dlib)
- - web crawler
- - 机器学习 vggface 配合自己的数据集，使用tensorflow和keras.但要注意，目前这些环境与vggface还不兼容，所以需要修改vggface的一些py文件。主要包括C:\Users\Administrator\AppData\Local\Programs\Python\Python311\Lib\site-packages\keras_vggface  下面的models.py和utils.py。其中
model.py修改如下：
from keras.layers import Flatten, Dense, Input, GlobalAveragePooling2D, \
    GlobalMaxPooling2D, Activation, Conv2D, MaxPooling2D, BatchNormalization, \
    AveragePooling2D, Reshape, Permute, multiply
from keras_applications.imagenet_utils import _obtain_input_shape
# from keras.utils import layer_utils
from tensorflow.python.keras.utils import layer_utils #
# from keras.utils.data_utils import get_file
from keras.utils import get_file  #
from keras import backend as K
from keras_vggface import utils
# from keras.engine.topology import get_source_inputs
from keras.utils import get_source_inputs #
import warnings
from keras.models import Model
from keras import layers

utils修改如下：
import numpy as np
from keras import backend as K
# from keras.utils.data_utils import get_file
from keras.utils import get_file #


个人网站
网站设计[Website Builder — Create a Website in Minutes — Squarespace](https://www.squarespace.com/)

LLM
- [FT对LLM的说明](https://baoyu.io/pages/ft/generative-ai?continueFlag=0598ea1b59b28e28492e27f27d20bd62)

参考

音乐人
* [Justin Ward](https://www.justinwardmusic.com/)
* [ANDREW HUANG](https://andrewhuang.com/)
* [Janie Bay](https://janiebay.com/)
* [Cardi B Offical Website](https://www.cardibofficial.com/)
* [Clint Smith](https://www.clintsmithiii.com/)

作家
* [Mitchell S. Jackson](https://www.mitchellsjackson.com/)
* [About - Ta-Nehisi Coates](https://ta-nehisicoates.com/about/)
* [Alexis Okeowo](https://www.alexisokeowo.com/)
* [Ibram X. Kendi](https://www.ibramxkendi.com/)
* [Mark Dawson: Author of the John Milton series.](https://markjdawson.com/)
* [rupi kaur](https://rupikaur.com/)
* [IT'S NEON YANG](https://neonyang.com/)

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
# 提取所有页面的链接地址和对应标题。为进一步收集所有正文内容做准备
import requests
from bs4 import BeautifulSoup
root_url="https://www.xbiquge.so/book/2661/" #这是小说的首页，所以叫root_url，包含所有章节链接和标题信息。但不包含单一章节的正文。  http://www.89wxw.com/read/618/   原来的打不开了
kv={'user-agent':'Mozilla/5.0'}
data=[] #data初始为空集，后面可以用append添加内容
novel=[]
r=requests.get(root_url,headers=kv) # headers 不是head
html=r.text
soup=BeautifulSoup(html, 'lxml')
for dd in soup.find_all("dd"):  #for 循环，遍历所有dd下的a，a项目是一个词典，包含link的后半段和标题
    link=dd.find("a")
    if not link:
        continue
    data.append(("https://www.xbiquge.so/book/2661/%s"%link["href"],link.get_text())) # 构成总目录，包括0网址和1标题。a本身只包含后半段地址,href属性中，前半段都是统一的xbique.so，所以只要添加即可。用到append命令
# print(data)
for i in data:
    title=i[1] #每一章单独的title
    url=i[0]  #每一章单独的url,不是root_url
    rr=requests.get(url) #根据每一章的url得到其单独的页面
    rr.encoding=rr.apparent_encoding
    # rr.encoding=chardet.detect(rr.content)['encoding']
    soupp=BeautifulSoup(rr.text,'lxml') # 根据上述每章单独的页面做一碗汤
    # texts=soupp.find("div",id="content") 
    content=soupp.find("div",id="content").get_text() # 在汤中找到存放正文的位置
    # content = texts.text.strip().split('\xa0'*4)
    novel.append(content)
    with open("C://work/novel/%s.txt"%title,"w") as f:
        f.write(content)

# 测试单独的一章能不能被提取出来
novel=[]
url= "https://www.xbiquge.so/book/2661/39818088.html"
rr=requests.get(url)
rr.encoding=rr.apparent_encoding
    # rr.encoding=chardet.detect(rr.content)['encoding']
soupp=BeautifulSoup(rr.text,'lxml') # 根据上述每章单独的页面做一碗汤
    # texts=soupp.find("div",id="content") 
content=soupp.find("div",id="content").get_text() # 在汤中找到存放正文的位置
    # content = texts.text.strip().split('\xa0'*4)
novel.append(content)
print(novel)[:1000]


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
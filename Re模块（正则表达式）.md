## 1、re.search group
re.search('<正则表达式>'，<查找对象>).group(0)返回的是整体查找对象；
re.search('<正则表达式>'，<查找对象>).group(1)返回的是正则表达式中的第一个括号返回的查找对象；
``
## 2、re.split
这个比str.split更好用，它支持多字符分类
` re.split(' |\;|\.', <string>) # 用|间隔来分割`
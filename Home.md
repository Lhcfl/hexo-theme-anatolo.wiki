安装主题
----

1. Clone主题至目录:

``` 
git clone https://gitee.com/Lhcfl/hexo-theme-anatolo.git themes/Anatolo

或者直接下载主题zip包解压至主题目录下，重命名为Anatolo

```

2. 安装依赖

```
npm install hexo-renderer-pug --save
npm install hexo-renderer-stylus --save

```

3. 主题配置
复制`_config.example.yml`为`_config.yml`  
修改hexo根目录下的 `_config.yml` ： `theme: Anatolo`


4. 更新主题
在Anatolo的目录下
```
git pull origin master

```

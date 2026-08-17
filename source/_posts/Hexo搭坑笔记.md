---
title: Hexo搭坑笔记
date: 2020-11-27 19:51:36
updated: 2020-11-29 14:51:58
tags: Blog搭建
photos: /img/78862613_p0_master1200.jpg
---
> *本篇主要用于记录由于~~重度拖延症~~各种各样的原因原本计划年初动工却直到年底我才开始搭建博客的踩坑经历*

整体搭建过程参考[这篇文章](https://zhuanlan.zhihu.com/p/26625249)，Hexo主题样式来自RandomYang设计的[Paper](https://www.randomyang.top/2019/12/01/hexo%E5%8D%9A%E5%AE%A2%E4%B8%BB%E9%A2%98%E3%80%8Cpaper%E3%80%8D%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%91/)，~~过于好看直接打压了我的消极怠工情绪，~~题图ID=78862613。

以下是~~自弹自唱~~自问自答：

## Q&A

Q：在**安装Hexo**的时候，执行`hexo init blog`命令后报错：’hexo’不是内部或外部命令，也不是可运行的程序。

A：检查系统环境变量配置，将hexo的安装目录加入系统变量的Path中。

* * *

Q：在**修改`_config.yml`配置文件**的时候，因为用了一对’’’进行注释，执行`hexo g`命令后报错。

A：~~虽然很蠢但是~~删掉就好啦。BTW，yml不支持多行注释。

* * *

Q：页脚添加访客人数和总访问量。

A：实现参考[这篇博客](https://chrischen0405.github.io/2018/09/11/post20180911/)。因为我用的主题是Paper，所以需要修改`\themes\paper\layout\includes`目录下的`footer.pug`文件。因为完全不会写pug，所以找了一个[HTML转PUG](http://html2jade.org/)的小工具。

在`copyright`信息前加入以下代码即可：

```pug
script(async='' src='//busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js')
  span#busuanzi_container_site_pv
    | 本站总访问量
    span#busuanzi_value_site_pv
    | 次
  span.post-meta-divider |
  span#busuanzi_container_site_uv
    | 本站访客数
    span#busuanzi_value_site_uv
    | 人 
```

* * *

Q：在**设置SSH免密使用`hexo d`命令**时，在`\blog\.deploy_git`目录下执行`git remote -v`命令用于查看当前传输协议后无显示。

A：参考[这篇博客](https://blog.csdn.net/hhgggggg/article/details/77853665)，不再赘述。

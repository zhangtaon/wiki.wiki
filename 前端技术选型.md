## [开发环境](https://github.com/zhangtaon/wiki/wiki/%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)

## 技术栈

    截止目前npm每周下载量与cnpm（国内淘宝镜像）的一个对比
name | npm下载量 | cnpm下载量
-|-:|-:
react       | 5,363,959 | 56,521 |
vue         | 970,385   | 81,769 |
angular     | 440,213   | 1,559 |

vue技术栈 | 应用场景 | npm下载量 | cnpm下载量
-|-|-:|-:
element-ui  | pc | 115,615   | 48,436  
ant-design-vue | pc |6,341 |16,212     
iview       | pc |18,617    | 11,121
weex-toolkit| 移动 |2,798     | 1,154

react技术栈 | 应用场景 | npm下载量 | cnpm下载量
-|-|-:|-:
react-native| 移动 | 283,862   | 12,948
antd   | pc |214,530   |  32,748    
antd-mobile | 移动 | 11,515    | 8,706


    1.npm得出pc部分推荐react+antd；移动推荐reactNative、antd-mobile
    2.cnpm国内镜像看得出pc部分推荐vue+elementUI；但移动端仍然是推荐reactNative、antd-mobile
    3.从开发人员技能一致上推荐pc react+antd 移动reactNative、antd-mobile

    4.如果移动端需求不多，或要求不高的情况，依据国情可以考虑pc使用vue+elementUI 移动weex

    5.从社区方面react社区资源丰富，vue处于迅速崛起阶段
    6.从门槛方面vue上手更容易
[webpack](https://webpack.github.io/)

[sass](https://sass-lang.com/guide)

[es6](http://es6.ruanyifeng.com/)

[React](https://reactjs.org/)

[Ant Design](https://ant.design/index-cn)

[Ant Design Mobile](https://mobile.ant.design/index-cn)

## 技术储备demo

  列表、详情、弹框、表单

## 脚手架功能预览

 babel解析es6

 解析sass

 处理图片

 eslint代码规范化检查
 
 合并压缩js

 hash资源文件

 资源文件产出sourcemap

 热更新

 本地mock

 上线打包构建

 开发环境构建

 构建分离

 ## 大前端架构node开发两种策略

 1.BFF（Backend for Frontends）架构，服务端设计的API接口面向通用的服务，不需要面向UI，各种端的UI差异，由BFF层负责适配。可以让后端更加专注于业务逻辑和数据服务

 2.拆分一些业务模块进行开发（微服务的理念）

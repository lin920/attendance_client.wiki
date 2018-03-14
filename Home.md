# 企业微信扫一扫授权遇到的问题

1.  企业微信api
   网站内嵌入企业微信二维码实现方法：
   步骤一：引入JS文件
   在需要展示企业微信网页登录二维码的网站引入如下JS文件，（支持https）：
   http://rescdn.qqmail.com/node/ww/wwopenmng/js/sso/wwLogin-1.0.0.js

   步骤二：在需要使用微信登录的地方实例以下JS对像
   window.WwLogin({
        "id" : "wx_reg",  
        "appid" : "",
        "agentid" : "",
        "redirect_uri" :"",
        "state" : "",
        "href" : "",
   });
2.  vue引入远程js文件
   在vue里引入第三方js文件方法，网上有一种实现（[组件中引用](https://juejin.im/entry/58a3c5542f301e00698f5469)），
  这种方法有个问题就是，window.WwLogin实现与js文件引用顺序问题。
  vue的声明周期如图：
![vue实例生命周期](https://segmentfault.com/img/remote/1460000012510450)
  这种实现方式总会出现window.WwLogin无法调用的问题。
  经过查找，还有另外一种实现js引用的方法：
  * 在index.html里引用js文件：
    >     <script src="http://rescdn.qqmail.com/node/ww/wwopenmng/js/sso/wwLogin-1.0.0.js" type="text/javascript" charset="utf-8"></script>

  * 然后在mounted钩子里实现：
   > mounted(){
>             window.WwLogin({
>                 "id" : "wx_reg",  //显示二维码的容器id
>                 "appid" : "ww22c9df14d89aff1f",//企业微信的cropID，在 企业微信管理端->我的企业 中查看
>                 "agentid" : "1000003",         //授权方的网页应用ID，在具体的网页应用中查看
>                 "redirect_uri" :"http%3a%2f%2f155.test.intra.guocihuatai.com%2fui",   //重定向地址，需要进行UrlEncode
>                 "state" : "guocihuatai",   //用于保持请求和回调的状态，授权请求后原样带回给企业。该参数可用于防止csrf攻击（跨站请求伪造攻击），建议企业带上该参数
>                 "href" : "",    //自定义样式链接，企业可根据实际需求覆盖默认样式。详见文档底部FAQ

>             });
>         }
微信小程序Reader&Movie 
===================================  
   
运行项目
-----------------------------------  
 #### 下载微信web开发者工具，clone项目到本地，用微信web开发者打开项目，模拟器上（编译或CTRL+S）查看项目
      git clone https://github.com/sunshine824/WeChat_Reader-Movie.git
 #### 最后模拟器上效果如下：
  ![](https://github.com/sunshine824/WeChat_Reader-Movie/blob/master/static/jdfw.gif)
  
 项目结构
-----------------------------------

 注意事项
-----------------------------------
      1.如何设置纵向轮播:vertical="{{true}}"

      2.如何阻止事件冒泡:catch+事件

      3.wx.navigateTo 是平行跳转，由主页面跳到子页面 跳转后会触发 onHide
        wx.redirectTo 是平级跳转 跳转后会触发 onUnload 

      4.如果页面使用了tabBar组件，只能使用wx.switchTab实现跳转，wx.navigateTo、wx.redirectTo则不行

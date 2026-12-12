<p><h1 align="center">网上图书商城</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

网上图书商城，前端 JSP + jQuery，后端 Servlet，采用购物车与订单模型完成从浏览、搜索、加购到支付的全流程。用户可通过树形分类、普通/高级搜索（书名、作者、出版社）查找图书，加入购物车后结算并提交订单；管理员维护两级分类、图书信息和订单状态。

### 访问与账号

- 前端登录：http://localhost:8080/goods/jsps/user/login.jsp
  - 用户：user / 密码：123456
- 后端登录：http://localhost:8080/goods/adminjsps/login.jsp
  - 管理员：admin / 密码：123456

### 技术实现

- 前端：JSP、jQuery
- 后端：Servlet
- 核心代码模块：BookServlet、CategoryServlet、CartItemServlet、OrderServlet、UserServlet、AdminBookServlet、AdminCategoryServlet、AdminOrderServlet；辅助类包含 CartItem、OrderItem、PageBean、PaymentUtil、LoginFilter / AdminLoginFilter。

### 主要功能

#### 用户：

- 基本功能：登录、注册、退出、修改密码
- 图书浏览：树形分类、普通搜索、高级搜索、图书详情
- 购物流程：加入购物车、购物车管理、批量结算、填写收货地址、提交订单、在线支付
- 订单管理：订单列表、详情查看、继续支付、取消订单

#### 管理员：

- 分类管理：一级/二级分类添加、修改、删除
- 图书管理：图书添加（书名、图片、价格、作者、出版社、分类等字段）、高级搜索、编辑、删除
- 订单管理：按未付款、已付款、已发货、交易成功、已取消等状态查看订单，支持详情与取消

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>


## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)
沙盒站点是奥斯卡的最小实现，其中所有的东西都处于默认状态。这对于探索奥斯卡的功能和开发新的特征是有用的。

**它只在奥斯卡的核心之上有一个显著的定制：**

- 指定了一个配置文件类，定义了几个简单的字段。这是为了演示奥斯卡的帐户部分，它对配置文件类进行内省，以构建组合的用户和配置文件窗体。

**请注意，有些东西是故意不在核心奥斯卡中实现的，因为它们是特定于域的。例如：**

- All tax is set to zero.所有税都设为零。
- 没有指定装运方法。默认的是免费送货，这将在结帐期间自动选择（因为这是唯一的选择）。
- No payment is required to submit an order as part of the checkout process. 不需要支付订单作为结账过程的一部分。

沙盒实际上是一个空白的画布，你可以在上面构建你的网站。

## 浏览外部沙盒站点
沙箱站点的实例每小时从主分支构建(自动构建) [具体查看->](http://latest.oscarcommerce.com)

> **警告!**

> 用户可以访问仪表板并编辑站点内容。因此，数据会变得相当混乱。定期清理。

### 本地安装

```shell
$ git clone https://github.com/django-oscar/django-oscar.git
$ cd django-oscar
$ mkvirtualenv oscar  # needs virtualenvwrapper
(oscar) $ make sandbox
(oscar) $ sandbox/manage.py runserver
```


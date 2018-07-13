This page explains how prices and availability are determined in Oscar. In short, it seems quite complicated at first as there are several parts to it, but what this buys is flexibility: buckets of it.

本页解释了如何在奥斯卡中确定价格和可用性。简而言之，一开始它似乎很复杂，因为它有几个部分，但它所买的是灵活性：桶。

# Overview

更简单的电子商务框架通常直接将价格与产品模型捆绑在一起：
```python
>>> product = Product.objects.get(id=1)
>>> product.price
Decimal('17.99')
```

Oscar, on the other hand, distinguishes products from stockrecords and provides a swappable ‘strategy’ component for selecting the appropriate stockrecord, calculating prices and availability information.
另一方面，奥斯卡将产品与库存记录区分开来，并为选择合适的库存记录、计算价格和可用性信息提供了一种可交换的“策略”组件。
```python
>>> from oscar.apps.partner.strategy import Selector
>>> product = Product.objects.get(id=1)
>>> strategy = Selector().strategy()
>>> info = strategy.fetch_for_product(product)

# Availability information
>>> info.availability.is_available_to_buy
True
>>> msg = info.availability.message
>>> unicode(msg)
u"In stock (58 available)"
>>> info.availability.is_purchase_permitted(59)
(False, u"A maximum of 58 can be bought")

# Price information
>>> info.price.excl_tax
Decimal('17.99')
>>> info.price.is_tax_known
True
>>> info.price.incl_tax
Decimal('21.59')
>>> info.price.tax
Decimal('3.60')
>>> info.price.currency
'GBP'
```

The product model captures the core data about the product (title, description, images) while a stockrecord represents fulfillment information for one particular partner (number in stock, base price). A product can have multiple stockrecords although only one is selected by the strategy to determine pricing and availability.

By using your own custom strategy class, a wide range of pricing, tax and availability problems can be easily solved.

产品模型捕获关于产品的核心数据（标题、描述、图像），而库存记录代表一个特定的伙伴（股票数量、基准价格）的履行信息。一个产品可以有多个库存记录，尽管只有一个是通过策略来确定定价和可用性的。
通过使用自己的自定义策略类，可以很容易地解决各种各样的定价、税收和可用性问题。

# 策略类 The strategy class
Oscar uses a ‘strategy’ object to determine product availability and pricing. A new strategy instance is assigned to the request by the basket middleware. A [`Selector`](http://docs.oscarcommerce.com/en/latest/ref/apps/partner.html#oscar.apps.partner.strategy.Selector) class determines the appropriate strategy for the request. By modifying the [`Selector`](http://docs.oscarcommerce.com/en/latest/ref/apps/partner.html#oscar.apps.partner.strategy.Selector) class, it’s possible to return different strategies for different customers.
奥斯卡使用“策略”对象来确定产品的可用性和定价。一个新的策略实例由篮子中间件分配给请求。选择器类为请求确定适当的策略。通过修改选择器类，可以为不同的客户返回不同的策略。
给定产品，策略类负责：
- Selecting a “pricing policy”, an object detailing the prices of the product and whether tax is known.
- Selecting an “availability policy”, an object responsible for availability logic (ie is the product available to buy) and customer messaging.
- Selecting the appropriate stockrecord to use for fulfillment. If a product can be fulfilled by several fulfilment partners, then each will have their own stockrecord.
- 选择一个“定价政策”，一个详细的产品价格和税收是否已知的对象。
- 选择一个“可用性策略”，一个负责可用性逻辑的对象（即可供购买的产品）和客户消息。
- 选择适当的库存记录用于实现。如果一个产品可以满足几个履行伙伴，那么每个将有自己的库存记录。

These three entities are wrapped up in a `PurchaseInfo` object, which is a simple named tuple. The strategy class provides `fetch_for_product` and `fetch_for_parent` methods which takes a product and returns a `PurchaseInfo` instance:

The strategy class is accessed in several places in Oscar’s codebase. In templates, a`purchase_info_for_product` template tag is used to load the price and availability information into the template context:
这三个实体被封装在一个简单的命名元组PuxaseInt对象中。策略类提供了FutCHYFURI产品和FETCHYFURNHORE方法，这些方法使用一个产品并返回一个PuxaseFielt实例：
策略类是在奥斯卡的代码库中的几个地方访问的。在模板中，使用PuffaseIn FoFiFor产品模板标签将价格和可用性信息加载到模板上下文中：

```python
{% load purchase_info_tags %}
{% load currency_filters %}

{% purchase_info_for_product request product as session %}

<p>
{% if session.price.is_tax_known %}
    Price is {{ session.price.incl_tax|currency:session.price.currency }}
{% else %}
    Price is {{ session.price.excl_tax|currency:session.price.currency }} +
    tax
{% endif %}
</p>
```

Note that the `currency` template tag accepts a currency parameter from the pricing policy.

Also, basket instances have a strategy instance assigned so they can calculate prices including taxes. This is done automatically in the basket middleware.

请注意，“货币”模板标签接受来自定价策略的货币参数。
此外，篮子实例有一个指定的策略实例，这样他们就可以计算包括税收在内的价格。这是在篮中间件中自动完成的。

# 这似乎很复杂…

虽然这可能看起来是一种很好的查找产品价格的方法，但它给开发者带来了巨大的灵活性。下面是一些你可以使用的策略类的例子：
- Transact in multiple currencies. The strategy class can use the customer’s location to select a stockrecord from a local distribution partner which will be in the local currency of the customer.
- Elegantly handle different tax models. A strategy can return prices including tax for a UK or European visitor, but without tax for US visitors where tax is only determined once shipping details are confirmed.
- Charge different prices to different customers. A strategy can return a different pricing policy depending on the user/session.
- Use a chain of preferred partners for fulfillment. A site could have many stockrecords for the same product, each from a different fulfillment partner. The strategy class could select the partner with the best margin and stock available. When stock runs out with that partner, the strategy could seamlessly switch to the next best partner.

- 以多种货币进行交易。策略类可以使用客户的位置来选择来自本地分销伙伴的库存记录，该本地分销伙伴将位于客户的本地货币中。
- 优雅地处理不同的税务模型。一种策略可以返回包括英国或欧洲游客的价格，但对美国游客不征税，只有在确认运输细节后才征税。
- 对不同的客户收取不同的价格。策略可以根据用户/会话返回不同的定价策略。
- 使用一系列的优先合作伙伴来实现。网站可以有相同的产品的许多库存记录，每个都来自不同的履行伙伴。策略类可以选择具有最佳保证金和可用库存的合作伙伴。当股票与合作伙伴耗尽时，该策略可以无缝切换到下一个最佳合作伙伴。

这些是其他电子商务框架所要解决的问题。

# API
All strategies subclass a common `Base` class:
所有策略分为一个共同的“基”类：

*class*`oscar.apps.partner.strategy.``Base`(*request=None*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Base)

The base strategy class

Given a product, strategies are responsible for returning a `PurchaseInfo` instance which contains:

- The appropriate stockrecord for this customer
- A pricing policy instance
- An availability policy instance

基础策略类
- 给定一个产品，策略负责返回一个采购信息实例，其中包含：
- 为该客户提供适当的库存记录
- 定价策略实例
- 可用性策略实例

- `fetch_for_line`(*line*, *stockrecord=None*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Base.fetch_for_line)

  Given a basket line instance, fetch a `PurchaseInfo` instance.This method is provided to allow purchase info to be determined using a basket line’s attributes. For instance, “bundle” products often use basket line attributes to store SKUs of contained products. For such products, we need to look at the availability of each contained product to determine overall availability.

给定一个篮子实例，获取一个PuxaseFipe实例。
提供这种方法允许使用篮子线的属性来确定购买信息。例如，“捆绑”产品经常使用篮子线属性来存储包含产品的SKU。对于这样的产品，我们需要查看每个包含的产品的可用性，以确定总体可用性。

`fetch_for_parent`(*product*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Base.fetch_for_parent)

Given a parent product, fetch a `StockInfo` instance
给定一个父产品，获取一个“StutkFo”实例。

`fetch_for_product`(*product*, *stockrecord=None*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Base.fetch_for_product)

Given a product, return a `PurchaseInfo` instance.

The `PurchaseInfo` class is a named tuple with attributes:

- `price`: a pricing policy object.
- `availability`: an availability policy object.
- `stockrecord`: the stockrecord that is being used

If a stockrecord is passed, return the appropriate `PurchaseInfo` instance for that product and stockrecord is returned.

给定一个产品，返回一个PurraseEngor实例。
PuxaseFipe类是具有属性的命名元组：
- 价格：定价策略对象。
- 可用性：可用性策略对象。
- 库存记录：正在使用的库存记录
- 如果传递了一个StRead记录，则返回相应的PurraseEngor实例，并返回SturtRead。

Oscar also provides a “structured” strategy class which provides overridable methods for selecting the stockrecord, and determining pricing and availability policies:
奥斯卡还提供了一个“结构化”策略类，它提供了用于选择股票记录的可重写方法，并确定了定价和可用性策略：


> *class*`oscar.apps.partner.strategy.``Structured`(*request=None*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured) 

A strategy class which provides separate, overridable methods for determining the 3 things that a `PurchaseInfo` instance requires: 
一个策略类，它提供了单独的、可重写的方法来确定“PuffaseIngIn”实例需要的3件事：

1. A stockrecord
2. A pricing policy
3. An availability policy

1。股票记录
2。定价政策
3。可用性策略
> `availability_policy`(*product*, *stockrecord*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.availability_policy) 

Return the appropriate availability policy 返回适当的可用性策略

> `fetch_for_parent`(*product*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.fetch_for_parent) 

Given a parent product, fetch a `StockInfo` instance  给定一个父产品，获取一个StutkFo实例。

> `fetch_for_product`(*product*, *stockrecord=None*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.fetch_for_product) 

Return the appropriate `PurchaseInfo` instance.
This method is not intended to be overridden.

返回相应的PurraseFielt实例。
此方法不打算重写。

> `pricing_policy`(*product*, *stockrecord*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.pricing_policy) 

Return the appropriate pricing policy  返回适当的定价政策

> `select_children_stockrecords`(*product*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.select_children_stockrecords) 

Select appropriate stock record for all children of a product 为产品的所有儿童选择适当的库存记录

> `select_stockrecord`(*product*)[[source\]](http://docs.oscarcommerce.com/en/latest/_modules/oscar/apps/partner/strategy.html#Structured.select_stockrecord) 

Select the appropriate stockrecord  选择适当的库存记录

For most projects, subclassing and overriding the `Structured` base class should be sufficient. However, Oscar also provides mixins to easily compose the appropriate strategy class for your domain. 

对于大多数项目，子类和重写“结构化”基类应该足够了。不过，奥斯卡还提供了MIXIN，方便为您的域编写适当的策略类。

## Currency 日元汇率

Oscar allows you to define a currency code for each stock - a text field that defaults to `settings.OSCAR_DEFAULT_CURRENCY`.

By default, Oscar expects all products added to a single basket to have the same currency. It does not however do any logic to select the appropriate stock record to achieve this - you must implement this yourself in the [`select_stockrecord()`](http://docs.oscarcommerce.com/en/latest/ref/apps/partner.html#oscar.apps.partner.strategy.Structured.select_stockrecord) method. Oscar does not determine or store user currency and uses it only for formatting product price. More complex logic, like currency switch or conversion can be implemented additionally.

More about currency formatting configuration - [OSCAR_CURRENCY_FORMAT](http://docs.oscarcommerce.com/en/latest/ref/settings.html#currency-format-setting).

奥斯卡允许您为每个股票定义一个货币代码——一个默认为“Stask.OsCARDeFultTyCurrar”的文本字段。
默认情况下，奥斯卡预期添加到单个篮子中的所有产品都具有相同的货币。然而，它没有任何逻辑来选择适当的股票记录来实现这一点——您必须在[ [选择TyStReLogReordNo（）] ]中实现这一点（http://dcs.OsCARCux.com）/Eng/Endo/Ref/Apps/Palm。奥斯卡不确定或存储用户货币，仅用于格式化产品价格。更复杂的逻辑，如货币开关或转换，可以另外实现。
更多关于货币格式化配置——[ OsCARCurryCyyGyFrase]（http://DOCS.OsCARCudio.COM/En/Nest/Ref/Stase.

## Loading a strategy 加载策略

Strategy instances are determined by the `Selector` class:

策略实例由选择器类决定：



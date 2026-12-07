# 同导图复用

<!-- 
    本文件隶属于在 GitHub 上开源的 DITA 培训项目。
    使用许可和版权声明，请参见 LICENSE 文件和 docs/notice.md 文件。
-->

通常，主题复用是指一个主题在**多张导图**中重复使用。但偶尔，一个主题也可能在**一张导图**中重复使用。

例如，有一张用来收集培训课件的 DITA 导图，可能需要反复介绍如何练习。你可以编写一个通用的主题来介绍练习方法。每次练习之前，复用这个主题就行了。这可比每次都单独写一篇介绍方便多了！

要在一张导图中复用同一个主题，需要为引用该主题的 `<topicref>` 元素添加 `copy-to` 属性。

```xml
<map>
	...
	<topicref href="my_topic.dita" copy-to="first_copy.dita"/>
	...
	<topicref href="my_topic.dita" copy-to="second_copy.dita"/>
	...
</map>
```

使用 `copy-to` 是为了防止指向该主题的交叉引用出错。如果创建一个指向该主题的交叉引用或其他链接，该方法可以确保该链接指向一个正确的实例。

最佳实践是，为引用该主题的 `<topicref>` 元素**都添加** `copy-to` 属性，不要跳过第一个引用该主题的 `<topicref>` 元素。对内容进行重组时，很容易忘记复用了主题这回事儿。

如果一张导图或书籍导图中引用了若干子导图，而且每个子导图中都引用了同一个主题，每个引用该主题的 `<topicref>` 元素都必须添加 `copy-to` 属性。生成文档时，预处理程序会将所有子导图合并到主导图中，生成一张完整的总导图。然后，使用这张总导图生成文档。

你可以使用 `<navtitle>`、`<linktext>` 和 `<shortdesc>` 元素为复用的主题设置独一无二的标题和简介。

```xml
<map>
	...
	<topicref href="my_topic.dita" copy-to="first_copy.dita">
		<topicmeta>
			<navtitle>第一个副本的导航标题</navtitle>
			<linktext>第一个副本的链接文本</linktext>
			<shortdesc>第一个副本的简介。</shortdesc>
		</topicmeta>
	</topicref>
	...
	<topicref href="my_topic.dita" copy-to="second_copy.dita">
		<topicmeta>
			<navtitle>第二个副本的导航标题</navtitle>
			<linktext>第二个副本的导航标题</linktext>
			<shortdesc>第二个副本的简介。</shortdesc>
		</topicmeta>
	</topicref>
	...
</map>
```

# 复用导图

<!-- 
    本文件隶属于在 GitHub 上开源的 DITA 培训项目。
    使用许可和版权声明，请参见 LICENSE 文件和 docs/notice.md 文件。
-->

## 课堂讲解

有些内容可以收集在导图中，在多个文档中复用。例如，前言里的一些内容块可能在一系列文档里都适用。有些书籍的参考资料可能是相同的。一些相互关联的出版物，术语表和附录可能也是相同的。

你可以为这些反复出现的内容创建一张导图（也叫“子导图”），再在其他导图或书籍导图中复用这张导图。

## 随堂练习

1. 打开文件 `reuse_basic_samples/reusing_topics_and_maps/_m_breeds.ditamap`。该文件是一张子导图的示例（文件名是 `_m_breeds.ditamap`），里面是鸭子品种的参考信息。文件名中的前缀 `_m_` 是为了在文件系统中将所有导图集合在一起，并且显示在文件列表的最上方，以便于查找。

    ```xml
    <map>
    	<title>鸭子品种参考信息</title>
    	<topicmeta>
    		<category>参考信息导图</category>
    	</topicmeta>
    	...
    	<topicref href="r_mallard.dita"/>
    	<topicref href="r_muscovy.dita"/>
    	...
    </map>
    ```

2. 为 `_m_keeping_ducks_start.ditamap` 文件创建一个副本，然后在编辑器中打开。在这张导图中，插入一个 `<topicref>` 元素，引用子导图 `_m_breeds.ditamap`，并添加属性 `format="ditamap"`。

    ```xml
    <map>
    	<title>养鸭子</title>
    	...
    	<topicref href="_m_breeds.ditamap" format="ditamap"/>
    	...
    </map>
    ```

    或者，也可以使用 `<mapref>` 元素引用子导图：

    ```xml
    <map>
    	<title>养鸭子</title>
    	...
    	<mapref href="_m_breeds.ditamap"/>
    	...
    </map>
    ```

    子导图中可以引用其他子导图（使用 `<mapref>` 或 `<topicref format="ditamap">`）。

    **关于书籍导图和子导图的注意事项如下：**在书籍导图中，`<mapref>`（或 `<topicref format="ditamap">`）元素不能作为顶层元素 。在书籍导图中，可以复用导图，但只能插入到顶层元素（即 `<frontmatter>`、`<chapter>`、`<part>`、`<appendixes>`、`<appendix>` 和 `<backmatter>`）中。所以，子导图中不能包含这些顶层元素。

3. 对照[随堂练习的参考答案] (`reuse_basic_samples/reusing_topics_and_maps/_m_keeping_ducks.ditamap`)，自行批改一下你刚刚完成的练习作业 (`reuse_basic_samples/reusing_topics_and_maps/_m_keeping_ducks_start.ditamap`)。

<!-- links -->
[随堂练习的参考答案]: sa_maps_and_topics.md#_2

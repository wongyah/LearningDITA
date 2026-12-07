# 合并导图

<!-- 
    本文件隶属于在 GitHub 上开源的 DITA 培训项目。
    使用许可和版权声明，请参见 LICENSE 文件和 docs/notice.md 文件。
-->

## 课堂讲解

在上一节的示例中，子导图（`_m_breeds.ditamap`）中包含了 `<title>` 和 `<topicmeta>` 元素。这些元素可以为搜索引擎提供元数据，也可以让其他写作人员了解子导图的用途，属于 DITA 最佳实践。但请注意，文档发布程序在发布文档时会丢弃这些内容。

发布文档时，导图或书籍导图中的子导图先要合并到一张总导图中，再通过总导图生成文档。

下表列出了子导图中常用的一些元素，并说明了文档发布程序在合并子导图时会如何处理它们。

| 元素 | 合并到总导图中 |
| ---- | ---- |
| `<title>` | 丢弃 |
| `<topicmeta>` | 丢弃 |
| 主题中的 `<topicref>` | 原样复制 |
| `<topicref format=“ditamap”>` | 替换为目标导图（`href` 的属性值）中的内容 |
| `<mapref>` | 替换为目标导图（`href` 的属性值）中的内容 |
| `<topichead>` | 原样复制 |
| `<topicgroup>` | 原样复制 |
| `<reltable>` | 原样复制 |

## 随堂练习

1. 为下面的文件创建各一个副本，然后在编辑器中打开。

    - `reuse_basic_samples/reusing_topics_and_maps/_m_wild_ducks_start.ditamap`
    - `reuse_basic_samples/reusing_topics_and_maps/_m_domestic_ducks_start.ditamap`

2. 在两个子导图的最后一个主题引用后面，分别插入一个指向 `c_duck_safety.dita` 的主题引用。

3. 保存并关闭两张子导图。

4. 打开导图 `reuse_basic_samples/reusing_topics_and_maps/_m_ducks_start.ditamap`. 这张导图复用了你刚刚编辑过的子导图。你在两个子导图中添加的主题（`c_duck_safety.dita`）应该会出现在这张导图。

5. 对照[随堂练习的参考答案] (`reuse_basic_samples/reusing_topics_and_maps/_m_ducks.ditamap`)，自行批改一下你刚刚完成的练习作业。

<!-- links -->
[随堂练习的参考答案]: sa_maps_and_topics.md#_2

---
name: Markdown文档优化
description: 阅读 Markdown 文档，在文档顶部添加 YAML Front Matter 结构。
allowed-tools: 
disable: false
---
# Markdown文档优化技能

## 技能概述
**Markdown文档优化**技能专为阅读和处理Markdown文档设计，核心功能是在文档顶部自动添加或完善YAML Front Matter结构。YAML Front Matter是位于Markdown文件开头、用于定义文档元数据的标准方式，通常被三个短横线`---`包裹。

该技能能识别文档内容，智能提取关键信息生成规范的Front Matter，提升文档的可维护性和元数据完整性，尤其适用于技术文档、博客文章等项目。

## 核心能力
- **智能识别**：分析Markdown文档内容，提取潜在标题、核心主题、关键词等信息。
- **Front Matter生成与补全**：在文档顶部自动生成或补全结构化的YAML Front Matter区块。
- **内容推断**：根据文档正文，智能推断并建议相关的元数据字段（如标签、分类、描述等）。
- **格式验证**：确保生成的YAML语法正确，符合规范。

## 工作流程
1.  **读取文档**：接收用户提供的Markdown文档内容。
2.  **内容解析**：解析文档，重点关注以下元素：
    *   主标题（首个一级标题）。
    *   文档开头段落的主要内容。
    *   存在的特定关键词或代码块语言提示。
3.  **元数据推断**：基于解析结果，为Front Matter字段推荐值：
    *   `title`：优先使用文档内首个一级标题，若无则尝试从正文开头概括。
    *   `description`：提取文章首段或核心段落的核心句作为摘要。
    *   `tags`/`categories`：分析全文高频词、特定章节（如“## 总结”）或代码块语言，生成关键词或分类建议。
    *   `date`：若文档中原有日期信息，则提取；否则可建议为当前日期或留空。
4.  **生成Front Matter**：在文档顶部插入YAML格式的Front Matter区块。例如：
    ```yaml
    title: 您的文档标题
    description: 关于文档内容的简要说明。
    date: 2025-04-15
    tags: [标记1, 标记2]
    categories: [分类1]
    ```
5.  **输出结果**：返回已添加Front Matter的完整文档内容，供用户确认或使用。

## Front Matter 关键属性详解
根据常见实践，以下YAML Front Matter属性在Markdown文档优化中非常有用：

| 属性 | 类型 | 说明 | 示例 |
| :--- | :--- | :--- | :--- |
| `title` | 字符串 | 文档主标题，用于页面显示和识别 | `title: Go 和 Python 的区别` |
| `description` | 字符串 | 文档摘要，利于SEO和预览 | `description: 深入解析Kubernetes的架构。` |
| `date` | 字符串 | 文档发布日期或最后更新日期 | `date: 2025-04-15` |
| `tags` | 数组 | 文档关键词，便于分类和检索 | `tags: [Go, Python, 对比]` |
| `categories` | 数组 | 文档所属分类 | `categories: [编程, 教程]` |
| `author` | 字符串/对象 | 文档作者 | `author: uonun` 或 `author: name: uonun` |
| `slug` | 字符串 | 自定义URL路径 | `slug: /blog/go-python-diff` |

此外，技术文档可能包含`versions`属性用于版本控制，博客文章可能包含`image`属性指定封面图。

## 使用示例
**场景：为用户的一篇未格式化的Markdown笔记添加Front Matter**

*   **用户输入**：（一篇Markdown文档内容）
    ```markdown
    # 浅谈人工智能的现状

    本文旨在简要介绍当前人工智能领域的一些发展趋势。机器学习，尤其是深度学习，是推动进展的关键力量。
    ## 主要应用
    ...（后续内容）...
    ```
*   **技能处理**：
    1. 解析内容，识别标题“浅谈人工智能的现状”和首段描述。
    2. 推断关键词如“人工智能”、“机器学习”、“深度学习”。
    3. 生成Front Matter建议。

*   **技能输出**：（返回整理后的文档）
    ```markdown
    ---
    title: 浅谈人工智能的现状
    description: 本文简要介绍当前人工智能领域的发展趋势，重点提及机器学习与深度学习的作用。
    date: 2026-01-09
    tags: [人工智能, 机器学习, 深度学习]
    categories: [技术, 科普]
    ---

    # 浅谈人工智能的现状
    本文旨在简要介绍当前人工智能领域的一些发展趋势。机器学习，尤其是深度学习，是推动进展的关键力量。

    ## 主要应用
    ...（后续内容）...
    ```

## 注意事项

* 兼容性：生成的YAML Front Matter需符合YAML 1.2规范，确保被Jekyll、Hugo、Hexo、Docusaurus等主流静态网站生成器正确识别。
* 已有Front Matter处理：若文档已存在Front Matter，技能应能识别并将其与新增信息合并，避免重复或冲突。
* 字段灵活性：技能应允许用户自定义需要添加或重点关注的Front Matter字段。
* 特殊字符转义：处理包含特殊字符（如单引号）的值时，需遵循YAML转义规则。
* 非 YAML Front Matter 部分（即原始正文部分）严谨修改，不要修改任何文本，不要画蛇添足添加维护信息等！
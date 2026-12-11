# MathProofKB-Design

**A mathematical knowledge management system that connects handwritten notes, structured knowledge objects, and bidirectional references.**

MathProofKB explores a practical way to build a growing network of mathematical knowledge without forcing every handwritten note to be converted into digital text first.

> The central idea: preserve the original handwritten work, make mathematical concepts independently addressable, and connect them through explicit, traceable relationships.

[English](#overview) · [中文](#中文说明)

## Overview

Ordinary note-taking tools are good at storing and categorizing content. Mathematical learning has an additional challenge: knowledge is highly interconnected.

For example:

- A single exercise may use several definitions, theorems, and lemmas.
- A theorem may appear in many proofs and exercises.
- When reading a theorem, it is useful to know not only its statement, but also where and how it has been used.
- When reviewing an exercise, it is useful to navigate back to every relevant concept and its original explanation.

MathProofKB aims to make these relationships explicit and navigable.

## Core goals

1. **Treat mathematical knowledge as structured objects.** Definitions, theorems, lemmas, exercises, and notes should have stable identities rather than existing only as text inside a long document.
2. **Build bidirectional references.** From an exercise, navigate to the definitions and results it uses; from a theorem, find the proofs and exercises that refer to it.
3. **Preserve native handwriting.** Handwritten notes created on a tablet are first-class content—not merely screenshots that must be converted into text.
4. **Support anchors and precise navigation.** An anchor can point to a selected handwritten region, formula, text passage, or electronic block, and link it to a knowledge object.
5. **Allow gradual digital organization.** Electronic LaTeX or structured text can be added when useful, without making full transcription a prerequisite for using the knowledge network.

## Handwriting and electronic content

The system is intended to preserve both forms when they exist:

- **Handwritten version:** the original tablet pen data, including its stroke-level information and location.
- **Electronic version:** structured text and LaTeX that can be searched, edited, copied, and reused.

Both versions belong to the same underlying knowledge object. A search result should be able to show both entry points when both are available.

The two carriers should not be forced to have identical revision counts. Each maintains its own revision state. The system records the last confirmed alignment pair, so it can identify when one or both sides have changed since they were last checked.

The goal is not to keep every historical version forever. The priority is to protect current content from accidental deletion or silent loss, with limited undo, recoverable deletion, and explicit recovery points where appropriate.

## Anchors and relationships

A key design principle is to separate:

- **Identity and meaning:** which knowledge object an anchor refers to, and the relationship it represents.
- **Location and carrier:** where the referenced content currently lives, whether in handwritten strokes or electronic blocks.

This separation should allow a handwritten region to be reorganized or transcribed into electronic content without changing the identity of the knowledge object or breaking its references. When a reliable correspondence cannot be established automatically, the system should mark it for manual relocation or review rather than guessing.

## OCR is optional, not the foundation

Handwriting recognition may eventually help produce LaTeX drafts or searchable text. However, OCR is not the core dependency of this project.

The knowledge network, anchors, navigation, and preservation of original handwriting should work even when no recognition model is available. Recognition should be an optional, replaceable assistant—not an authority that silently changes the user's notes.

## Current status

This repository is a **public design and discussion space**. It is being used to clarify requirements and seek engineering feedback before publishing implementation code.

The project is at an early design and validation stage. The repository does not contain the private application source code, personal notes, handwriting data, or research datasets.

## Questions where feedback is especially welcome

- What data model would best represent knowledge objects, typed relationships, anchors, and reverse references?
- How should handwritten stroke locations remain stable when a user edits, erases, or rewrites part of a note?
- What is a robust way to align handwritten regions with electronic text or LaTeX blocks?
- How should independent handwritten/electronic revisions and their last confirmed alignment be represented?
- Which storage and migration strategy would keep the system lightweight, reliable, and maintainable over many years?
- What should be implemented first to validate the core workflow without overengineering it?

Practical criticism, alternative designs, and examples from existing systems are welcome.

---

## 中文说明

**MathProofKB 是一个面向数学学习的知识管理系统，尝试把平板手写笔记、结构化知识对象和双向引用关系连接起来。**

普通笔记软件主要解决内容记录与分类问题，而数学学习还存在一个更复杂的问题：知识点之间具有大量关联。

一道习题可能涉及多个定义、定理和引理；一个定理也可能被不同章节、证明和习题反复使用。我们希望将定义、定理、引理、习题等作为独立知识对象，建立可追踪、可跳转、可反向查询的关系网络。

### 核心需求

- 将定义、定理、引理、习题等作为具有稳定身份的独立知识对象。
- 支持知识点之间的结构化引用、反向追踪和引用统计。
- 从习题跳转到所用定义、定理；从定理反向查看引用它的证明与习题。
- 保留平板上的原生手写笔迹，不要求先把所有内容转换为电子文本。
- 在手写笔记的文字、公式或区域上建立锚点，并绑定到对应知识对象。
- 有需要时再补充 LaTeX 或电子整理版；同一知识对象可以同时提供手写版和电子版入口。

### 手写与电子版如何共存

手写版是原始内容载体，电子版是按需建立的结构化表达。两者共享同一个知识对象身份，但分别维护自己的修订状态，并记录上一次确认对齐时的版本组合。

我们不打算永久保存所有历史版本。更重要的是避免误删、丢失和引用断裂，因此需要有限撤销、可恢复删除和必要的恢复点。

### 锚点设计原则

将锚点的身份与关系同其当前位置解耦。手写内容的位置可以由页面、区域和笔画标识定位；电子内容的位置可以由块标识和文本偏移定位。

手写内容转为电子内容时，尽可能继承原有知识对象和锚点关系；无法可靠对应的位置应标记为待重新定位，而不是自动猜测。

### OCR 的定位

OCR 可以作为后续辅助模块，用于生成 LaTeX 草稿或提供检索线索，但不是系统成立的前提。即使没有 OCR，手写内容保存、知识引用、反向查询和跳转也应当能够独立工作。

### 希望请教的问题

1. 如何设计知识对象、关系边、锚点和反向引用的数据模型？
2. 手写笔迹局部修改后，如何维护锚点定位的稳定性？
3. 如何建立手写区域与电子文本、LaTeX 块之间可靠的对照关系？
4. 如何管理手写版与电子版各自的修订状态及对齐基线？
5. 如何选择轻量、可靠、便于长期迁移和维护的存储方案？
6. 应该先实现哪些最小功能，才能验证整个知识管理闭环？

欢迎有知识图谱、数据库、笔记软件、软件架构和独立开发经验的朋友提出建议。

---

**This project is seeking architectural feedback. It is not presenting a finished product or claiming that these design questions have already been solved.**

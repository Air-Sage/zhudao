# 授权说明

文件位置从各版本的文件夹（如 `v0.5.1/`）算起。

## 一、模型和图片

由公开数据改成的模型和画着它们的图片，按 **CC BY-SA 4.0** 继续共享：<https://creativecommons.org/licenses/by-sa/4.0/>。再利用时请保留下面的署名，并写明又做了哪些改动。

| 来源 | 署名 | 授权 | 用在哪里 |
|---|---|---|---|
| BodyParts3D | BodyParts3D – The Database Center for Life Science – CC-BY-SA 2.1 Japan，<https://dbarchive.biosciencedbc.jp/en/bodyparts3d/> | [CC BY-SA 2.1 JP](https://creativecommons.org/licenses/by-sa/2.1/jp/) | 人体外形、骨头、心脏、血管、手，以及墙上的 X 光片 |
| Z-Anatomy | Z-Anatomy – The open source atlas of anatomy – CC-BY-SA 4.0，<https://www.z-anatomy.com/> | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 同上，它以 BodyParts3D 为底子 |
| 人体参考图谱 HRA v2.6 | HuBMAP，<https://humanatlas.io>。三维器官：Kristen Browne、Heidi Schlehlein。依据可视人计划，Courtesy of the U.S. National Library of Medicine | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 讲解里放大的肝、胆囊和胆管（`assets/inside.glb` 里 `l_` 开头的部件，`assets/in-organs.jpg`） |

改动：合并、简化、平滑、切开、变形、重新上色，人物的脸和身材是另外捏的，伤口、骨折和病变是另外做的。美国国家医学图书馆和上面各方都没有为这个游戏背书。

墙上的 X 光片是用人体模型算出来的，不是任何病人的片子。

手术室、值班室、器械、布、线、腔镜里的画面和其余贴图是为这个游戏另外制作的。

开场主视觉 `assets/night.jpg` 由 OpenAI 图像模型为本游戏生成。

## 二、声音

说话的声音由即梦的语音模型 Seed Audio 1.5 合成，不是真人录音。其他声音由程序现场合成。

## 三、没有另行授权的部分

游戏的程序和文字没有另外声明授权。

## 四、three.js r180

在 `game.js` 里，头显部分有一处小改动。<https://threejs.org>

```text
The MIT License

Copyright © 2010-2025 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

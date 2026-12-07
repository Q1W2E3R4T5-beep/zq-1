# 安装与使用

这是AI工作流程skill，包含功能、接口、业务流程三部分。安装它不会自动安装浏览器、测试运行器或缺陷系统连接，也不会立即执行测试。

## Codex 本地安装

1. 解压压缩包，得到 guided-test-workflow 文件夹。
2. 将整个文件夹复制到 Codex 的 skills 目录。若已设置 CODEX_HOME，使用该目录下的 skills；否则 Windows 默认是 `%USERPROFILE%\.codex\skills`，macOS/Linux 默认是 `~/.codex/skills`。
3. 检查结构：`skills/guided-test-workflow/SKILL.md`。不要套成 `skills/guided-test-workflow/guided-test-workflow/SKILL.md`。
4. 已有同名skill时先备份个人修改，再更新文件；不要把旧项目的环境和凭据复制进共享skill。
5. 在新聊天中调用 `$guided-test-workflow`。如果当前会话尚未显示它，重新打开Codex后再试。

这台机器已安装，无需再次解压安装。其他AI宿主的skill发现目录不同，应按该宿主支持方式安装；本包没有为其他宿主验证自动加载。

## 文件结构

```text
guided-test-workflow/
  SKILL.md
  INSTALL.md
  agents/openai.yaml
  references/project-profile.md
  references/test-dimensions.md
  references/intake-and-cases.md
  references/automation-and-bugs.md
```

## 启动示例

「使用 $guided-test-workflow。项目是……，测试环境入口是……，这次测打印模块。请按功能、接口、流程三部分先调查再询问业务规则，生成用例供我评审；每道选择题最后保留其他／自行填写。」

可以只发截图开始。AI先识别能看到的内容，再询问无法从页面确定的规则；接口资料不足时单列待补，不编造接口。不必一次提供完整需求文档，也不要把密码写进聊天或skill。

## 后续使用

人工评审：例如「v1的TC-001到TC-008通过，TC-009修改为……」。AI按批准版本和ID进入执行准备，核对环境与操作范围后执行。

UI自动化需要实际可用的浏览器/电脑操作工具或项目运行器；API自动化按项目框架准备依赖。缺少工具时只交脚本并标未执行。报告、截图、录屏和Allure按实际可用能力生成，不因为安装skill而保证全部能力已具备。

禅道提单优先复用单独安装的 rh-product-feedback skill及本人既有连接配置；它不是本包附带组件。没有该skill或连接不可用时，先交Bug草稿并标未提交。

切换项目时换项目配置，共用流程继续复用；项目差异、用例人工批准、运行证据和缺陷归属保持隔离。

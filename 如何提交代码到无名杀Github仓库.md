以下是一份简化的快速指南，用于指导新人如何在GitHub上的开源项目“无名杀”上提交Pull Request (PR)：

### 步骤一：Fork项目到个人账户

1. 访问`https://github.com/libccy/noname`。
2. 在页面右上角找到并点击"Fork"按钮，将该项目复制到您的GitHub个人账户下。

### 步骤二：Clone到本地并设置上游仓库

1. 在本地终端，使用git clone命令将fork后的项目克隆到本地：
   ```
   git clone https://github.com/your-username/noname.git
   cd noname
   ```

2. 添加原项目（upstream）作为远程仓库以便后续同步更新：
   ```
   git remote add upstream https://github.com/libccy/noname.git
   git fetch upstream
   ```

### 步骤三：创建新分支并进行更改

1. 切换到PR指定的目标分支（此处是`PR-Branch`）并确保它是最新版本：
   ```
   git checkout -b your-feature-branch upstream/PR-Branch
   ```

2. 在此分支上进行代码修改、添加或删除，并确保符合项目编码规范和贡献指南。

3. 当完成修改后，将它们添加到暂存区：
   ```
   git add .
   ```

4. 提交变更：
   ```
   git commit -m "描述你的改动：新增功能/修复问题/改进文档等"
   ```

### 步骤四：推送分支到个人仓库

1. 将你的改动推送到你在GitHub上的fork：
   ```
   git push origin your-feature-branch
   ```

### 步骤五：创建Pull Request

1. 回到GitHub网站，进入你的`noname`仓库页面，你会看到一个提示，告知你有一个新的未推送分支。
2. 点击“Compare & pull request”按钮或者直接导航到“Pull requests”选项卡并点击“New pull request”。
3. 在对比页面，确认源分支是你的`your-feature-branch`，目标分支是`noname-project:PR-Branch`。
4. 填写PR标题和详细描述，包括为何做这些修改、如何测试、以及是否解决了某个Issue（如果有相关联的issue，请提及issue编号如`#123`）。
5. 如果项目有PR模板，务必按照模板填写所有必要信息。
6. 确认所有信息无误后，点击“Create pull request”。

### 步骤六：等待审阅与合并

1. 创建完PR后，通知项目维护者或核心成员，并等待他们对你的代码进行审阅。
2. 根据反馈做出相应修改，并及时更新到你的分支上。
3. 维护者接受你的PR并将其合并到`PR-Branch`后，你可以清理本地环境，比如删除已合并的feature分支。

以上就是向开源项目“无名杀”提交Pull Request的基本步骤。请根据实际情况调整命令和分支名称。同时，每个项目可能有不同的贡献指南，请务必遵守。

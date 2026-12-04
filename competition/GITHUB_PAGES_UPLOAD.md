# GitHub Pages 发布步骤

## 建议先保护身份

如果现有 GitHub 用户名包含真实姓名，而你不想公开真实身份，请先使用不含姓名的账号或修改公开用户名。仓库作者和提交记录也应使用“方嘻嘻”及 GitHub 提供的 `noreply` 邮箱，不要上传个人邮箱、聊天记录或测试者身份。

## 首次发布

1. 在 GitHub 新建一个 **Public** 仓库，例如 `cuhksz-reborn-game`。
2. 不要勾选自动创建 README，避免覆盖参赛版 README。
3. 解压 `github-pages-cuhksz.zip`。
4. 把解压后的全部内容上传到仓库根目录，包括：
   - `index.html`
   - `.nojekyll`
   - `README.md`
   - `competition/` 文件夹
5. 打开仓库 `Settings` → `Pages`。
6. `Source` 选择 `Deploy from a branch`；分支选择 `main`，目录选择 `/ (root)`。
7. 保存后等待 GitHub 生成网址。本项目当前网址为：

   [https://xixifang8.github.io/CUHKSZ_online/](https://xixifang8.github.io/CUHKSZ_online/)

8. 用无痕窗口和手机流量打开网址，确认无需登录即可开始游戏。
9. 确认根目录 `README.md` 和 `competition/PROJECT_SUBMISSION_COPY.md` 中的网址与浏览器地址一致。

## 后续更新

重新生成参赛包后，用新版文件覆盖仓库中的同名文件。等待 Pages 发布完成，再进行一次无痕测试。

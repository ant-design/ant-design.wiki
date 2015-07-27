Welcome to the ant-design wiki!

1. CHANGELOG.md & package.json
  - 在 CHANGELOG.md 里添加发布日志。
  - 在 package.json 里修改版本号。
    - version 改为此次发布的版本号。
    - stableVersion 同样改为此次发布的版本号。
  - 提交此次修改并发送 **pull request**。

2. Tag 打包 Zip
  - 在项目根目录下执行：

    ```bash
    npm run release
    ```

  - 执行完上面的命令后就会在项目 dist 文件夹下生成了此次发布的 zip 文件。

3. Release
  - 在 Github 上找到项目的根页面，在根页面的导航上找到 **releases** 并点击进入。
  - 填写好相关内容。
  - 将第二步生成的 zip 文件拖拽上传。
  - 最后点击左下角绿色的 **Publish release** 按钮发布。

4. Npm 发布
  - 在项目根目录下执行：

    ```bash
    npm publish
    ```

  - 执行完上面的命令后，整个发布过程结束。
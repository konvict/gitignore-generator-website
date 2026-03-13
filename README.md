# .gitignore 生成器网站

这是一个纯前端的 `.gitignore` 文件生成器。

Made By Google Gemini(gemini-2.5-pro)。

## 特性

- **搜索**: 快速查找超过150个模板。
- **多选**: 合并多个技术栈的 `.gitignore` 规则。
- **复制/下载**: 轻松将生成的内容复制到剪贴板或直接下载为 `.gitignore` 文件。
- **零依赖**: 无需后端，无需构建，上传即可使用。

## 如何部署

这是一个纯静态网站，部署非常简单。

1.  **准备文件**:
    确保您有以下四个文件：
    - `index.html`
    - `style.css`
    - `script.js`
    - `gitignore.json`

2.  **上传到服务器**:
    将这四个文件上传到您的 web 服务器的网站根目录。例如，对于 Nginx，通常是 `/usr/share/nginx/html` 或 `/var/www/html`。

3.  **配置 Nginx (示例)**:
    如果您的 Nginx 还没有配置，可以使用以下基本配置。

    ```nginx
    server {
        listen 80;
        server_name example.com; # 替换成您的域名或IP

        root /path/to/your/website/files; # 指向您上传文件的目录
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
    ```

4.  **访问网站**:
    在浏览器中打开您的服务器地址，即可开始使用。

---

模板数据来源: [github/gitignore](https://github.com/github/gitignore)

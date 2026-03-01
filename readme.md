# File-Server-Supabase

Static file browser and downloader for a **private Supabase Storage bucket**, exposed through **Caddy**.

This project lets users browse folders and download files from Supabase Storage without exposing your Supabase service directly.

---

## English (Default)

### 1) What this project includes

- `supabase-file-server/index.html`: file list UI (folder navigation + download)
- `supabase-file-server/config.js`: bucket name config
- `Caddyfile-supabase`: reverse proxy + lightweight cookie gate

### 2) Prerequisites

- A running Supabase instance (self-hosted or reachable endpoint)
- Caddy installed on your server
- A Supabase **anon key**
- A bucket you want to serve

### 3) Create bucket + read policy

Run in Supabase SQL editor (replace `YourBucketName`):

```sql
insert into storage.buckets (id, name, public)
values ('YourBucketName', 'YourBucketName', false);

create policy "anon can read YourBucketName"
on storage.objects
for select
to anon
using (
  bucket_id = 'YourBucketName'
);
```

### 4) Configure frontend bucket name

Edit `supabase-file-server/config.js`:

```js
window.__CONFIG__ = {
  bucketName: "YourBucketName",
};
```

### 5) Deploy static files

```bash
cp -r supabase-file-server /var/www/
```

### 6) Configure Caddy

Edit `Caddyfile-supabase` and replace:

- `yourfileserverdomain.com` → your public file server domain
- `yoursupabasedomain.com:8000` → your Supabase API host
- `xxxx` → your Supabase anon key (both `apikey` and `Authorization`)
- `yourKey` → random cookie token (recommend: `openssl rand -hex 16`)

Then append/apply it to Caddy config:

```bash
cat Caddyfile-supabase >> /etc/caddy/Caddyfile
systemctl reload caddy
```

### 7) How access works

- Browser opens your static page from Caddy
- Caddy sets cookie `dl_auth=yourKey`
- Requests to `/storage/v1/*` are blocked unless cookie matches
- Valid requests are proxied to Supabase with anon auth headers

### 8) Security notes

- The current model uses a **shared cookie token** as a lightweight gate
- If token leaks, anyone with it can read allowed bucket objects
- For stronger protection, place this behind your own auth layer (SSO/JWT/session)

### 9) Troubleshooting

- `403` from `/storage/v1/*`: cookie token mismatch or missing
- `401/403` from Supabase: wrong anon key or RLS/policy issue
- Empty list: wrong bucket name in `config.js` or no objects under prefix

---

## 中文说明

### 1）项目内容

- `supabase-file-server/index.html`：文件列表页面（目录浏览 + 下载）
- `supabase-file-server/config.js`：桶名配置
- `Caddyfile-supabase`：反向代理与简易 Cookie 访问控制

### 2）前置条件

- 可访问的 Supabase 服务（自建或可访问端点）
- 服务器已安装 Caddy
- Supabase 的 anon key
- 需要对外提供下载的存储桶

### 3）创建桶与读取策略

在 Supabase SQL 编辑器中执行（把 `YourBucketName` 替换为你的桶名）：

```sql
insert into storage.buckets (id, name, public)
values ('YourBucketName', 'YourBucketName', false);

create policy "anon can read YourBucketName"
on storage.objects
for select
to anon
using (
  bucket_id = 'YourBucketName'
);
```

### 4）配置前端桶名

编辑 `supabase-file-server/config.js`：

```js
window.__CONFIG__ = {
  bucketName: "YourBucketName",
};
```

### 5）部署静态文件

```bash
cp -r supabase-file-server /var/www/
```

### 6）配置 Caddy

编辑 `Caddyfile-supabase`，替换以下占位符：

- `yourfileserverdomain.com`：你的文件服务域名
- `yoursupabasedomain.com:8000`：你的 Supabase API 地址
- `xxxx`：Supabase anon key（`apikey` 与 `Authorization` 都要替换）
- `yourKey`：随机 Cookie 密钥（建议 `openssl rand -hex 16` 生成）

然后将配置加入 Caddy 并重载：

```bash
cat Caddyfile-supabase >> /etc/caddy/Caddyfile
systemctl reload caddy
```

### 7）访问流程

- 浏览器访问静态页面
- Caddy 下发 `dl_auth=yourKey` Cookie
- `/storage/v1/*` 请求若无有效 Cookie 会被拒绝
- Cookie 合法时，Caddy 代请求 Supabase Storage 接口

### 8）安全提示

- 当前方案是“共享 Cookie 密钥”的轻量访问控制
- 密钥泄露后，拿到密钥的人可访问策略允许范围内的对象
- 若要更安全，建议叠加你自己的登录态（SSO/JWT/Session）

### 9）常见问题

- `/storage/v1/*` 返回 `403`：Cookie 不匹配或未携带
- Supabase 返回 `401/403`：anon key 错误或策略未配置正确
- 页面空目录：`config.js` 桶名错误，或该路径下没有对象
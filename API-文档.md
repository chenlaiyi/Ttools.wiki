# API 文档

Ttools 提供了简洁的 Web API，支持图片尺寸转换和 Favicon 生成功能。

## 📋 API 概览

### 基础信息
- **Base URL**: `http://127.0.0.1:5000`
- **协议**: HTTP/HTTPS
- **数据格式**: multipart/form-data (文件上传)
- **响应格式**: HTML (重定向到结果页面)

### 认证
当前版本无需认证，所有接口均为公开访问。

## 🔗 接口列表

### 1. 主页面
```http
GET /
```

**描述**: 获取主页面，包含上传表单

**响应**: HTML 页面

---

### 2. 图片尺寸转换
```http
POST /upload
```

**描述**: 上传图片并转换为指定尺寸

#### 请求参数
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| `file` | File | ✅ | 图片文件 (PNG/JPG/JPEG) |
| `sizes` | Array | ✅ | 目标尺寸索引数组 |

#### 尺寸索引对照表
| 索引 | 尺寸 | 说明 |
|------|------|------|
| `0` | 28×28 | 小图标 |
| `1` | 108×108 | 中等图标 |
| `2` | 320×320 | 大图标/头像 |

#### 请求示例
```bash
curl -X POST http://127.0.0.1:5000/upload \
  -F "file=@example.jpg" \
  -F "sizes=0" \
  -F "sizes=2"
```

#### 响应
- **成功**: 重定向到结果页面
- **失败**: 返回错误信息的主页面

---

### 3. Favicon 生成
```http
POST /convert_favicon
```

**描述**: 上传图片并生成 Favicon

#### 请求参数
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| `file` | File | ✅ | 图片文件 (PNG/JPG/JPEG) |

#### 请求示例
```bash
curl -X POST http://127.0.0.1:5000/convert_favicon \
  -F "file=@logo.png"
```

#### 响应
- **成功**: 重定向到结果页面，包含 Favicon 预览
- **失败**: 返回错误信息的主页面

---

### 4. 下载转换后的图片
```http
GET /download/<size_index>
```

**描述**: 下载指定尺寸的转换图片

#### 路径参数
| 参数名 | 类型 | 描述 |
|--------|------|------|
| `size_index` | Integer | 尺寸索引 (0, 1, 2) |

#### 请求示例
```bash
# 下载 320×320 尺寸的图片
curl -O http://127.0.0.1:5000/download/2
```

#### 响应
- **成功**: 返回 PNG 格式的图片文件
- **失败**: 返回 400 错误

---

### 5. 下载 Favicon
```http
GET /download_favicon
```

**描述**: 下载生成的 Favicon 文件

#### 请求示例
```bash
curl -O http://127.0.0.1:5000/download_favicon
```

#### 响应
- **成功**: 返回 ICO 格式的 Favicon 文件
- **失败**: 重定向到主页面

---

### 6. Favicon 预览
```http
GET /favicon_preview/<session_id>
```

**描述**: 获取 Favicon 预览图片

#### 路径参数
| 参数名 | 类型 | 描述 |
|--------|------|------|
| `session_id` | String | 会话ID |

#### 响应
- **成功**: 返回 PNG 格式的预览图片
- **失败**: 重定向到主页面

## 📝 数据模型

### 支持的文件格式
```python
ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg'}
```

### 预设尺寸
```python
SIZES = [(28, 28), (108, 108), (320, 320)]
```

### Favicon 尺寸
```python
FAVICON_SIZES = [(16, 16), (32, 32), (48, 48)]
```

## 🔧 错误处理

### 常见错误码
| 状态码 | 描述 | 解决方案 |
|--------|------|----------|
| 400 | 请求参数错误 | 检查文件格式和参数 |
| 404 | 文件不存在 | 确认文件已上传且未过期 |
| 500 | 服务器内部错误 | 检查服务器日志 |

### 错误响应示例
```html
<!-- 错误信息会显示在主页面 -->
<div class="error">不支持的文件类型</div>
```

## 🛡️ 安全考虑

### 文件上传限制
- 仅支持图片格式 (PNG, JPG, JPEG)
- 文件大小建议 < 10MB
- 自动文件类型检测

### 会话管理
- 使用 Flask Session 管理用户状态
- 临时文件 1 小时后自动清理
- 每个用户独立的文件空间

## 📊 性能指标

### 处理能力
- 单次请求处理时间: < 5秒
- 支持并发请求: 10+
- 内存使用: < 100MB per request

### 文件限制
- 最大文件大小: 10MB
- 支持的最大尺寸: 4096×4096
- 临时存储: 自动清理

## 🔄 集成示例

### Python 集成
```python
import requests

# 图片尺寸转换
files = {'file': open('image.jpg', 'rb')}
data = {'sizes': ['0', '2']}  # 28×28 和 320×320
response = requests.post('http://127.0.0.1:5000/upload', 
                        files=files, data=data)

# Favicon 生成
files = {'file': open('logo.png', 'rb')}
response = requests.post('http://127.0.0.1:5000/convert_favicon', 
                        files=files)
```

### JavaScript 集成
```javascript
// 使用 FormData 上传文件
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('sizes', '0');
formData.append('sizes', '2');

fetch('/upload', {
    method: 'POST',
    body: formData
}).then(response => {
    // 处理响应
});
```

## 📈 扩展开发

### 添加新尺寸
```python
# 在 px.py 中修改
SIZES = [(28, 28), (108, 108), (320, 320), (512, 512)]  # 新增 512×512
```

### 自定义处理逻辑
```python
# 可以在转换过程中添加自定义处理
def custom_resize(img, size):
    # 添加水印、滤镜等
    processed_img = img.resize(size, Image.Resampling.LANCZOS)
    return processed_img
```

---

📚 **更多信息**: 查看 [开发指南](Development-Guide) 了解如何扩展和定制 API 功能。

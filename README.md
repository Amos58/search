# searchbash

一个简化的全局搜索工具，基于grep命令，提供便捷的全局搜索功能。

## 功能说明

`searchbash` 是一个bash脚本，用于在指定目录下递归搜索关键词，支持彩色高亮显示匹配结果。

- 递归搜索指定目录下的所有文件
- 彩色高亮显示匹配的关键词
- 显示匹配结果的行号
- 支持自定义搜索目录
- 可全局调用

## 安装步骤

1. 克隆或下载本项目到本地

```bash
git clone <repository-url>
cd searchbash
```

2. 给脚本添加执行权限

```bash
chmod +x search
```

3. 将脚本添加到全局路径或设置别名

### 方法一：添加到全局路径（推荐）

```bash
# 复制脚本到/usr/local/bin目录（需要sudo权限）
sudo cp search /usr/local/bin/
```

### 方法二：设置bash别名

```bash
# 编辑.bashrc文件
echo 'alias search="/path/to/search"' >> ~/.bashrc
# 重新加载.bashrc
source ~/.bashrc
```

## 使用方法

### 基本用法

```bash
search <keyword>
```

### 指定搜索目录

```bash
search <keyword> -file <directory>
```

## 示例

1. 在当前目录搜索关键词 "test"

```bash
search test
```

2. 在指定目录 `/home/user/project` 搜索关键词 "function"

```bash
search function -file /home/user/project
```

3. 在父目录搜索关键词 "error"

```bash
search error -file ..
```

## 技术实现

脚本的核心实现：

```bash
#!/bin/bash

# 解析命令行参数
keyword="$1"
dir="."

# 检查是否有-file选项
for ((i=2; i<=$#; i++)); do
    if [ "${!i}" = "-file" ]; then
        # 获取-file后面的目录参数
        next=$((i+1))
        if [ $next -le $# ]; then
            dir="${!next}"
        fi
        break
    fi
done

# 执行grep命令
grep -rn --color "$keyword" "$dir"
```

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request！

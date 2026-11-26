# 绕过地区限制

```bash
git clone https://github.com/cli117/antigravity-hakimi.git
cd antigravity-hakimi

# 方式一（推荐，需 Node.js）：自适应地区解锁
npm run unlock:cli

# 方式二：通过构建脚本直接执行 CLI 解锁（Linux 下直接运行即自动跳过桌面构建直跑 CLI）
bash ./build-hakimi.sh

# 方式三（无 Node.js 环境，纯 Python 3）：
python3 unlock/agy-cli/agy-patch.py --in-place

# 常用附加参数：只读检查 / 指定自定义路径
node scripts/cli-unlock.js --analyze
node scripts/cli-unlock.js --apply --binary "$(which agy)"
```
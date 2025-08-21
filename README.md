# Koske - 加密货币挖矿程序示例集合

## 项目简介

Koske 是一个教育性质的加密货币挖矿程序示例集合，展示了不同挖矿算法的实现原理和Stratum协议的基本用法。本项目仅用于学习和研究目的，不适用于实际挖矿操作。

## ⚠️ 重要声明

**本项目仅用于教育和研究目的！**
- 不适用于实际挖矿操作
- 不包含真实的挖矿算法实现
- 仅用于理解挖矿程序的基本架构和原理
- 请勿用于任何商业或非法用途

## 项目结构

```
Koske/
├── Koske_samples/           # 主要示例代码目录
│   ├── simple_ccminer.c     # 简化版ccminer示例
│   ├── simple_cpu_miner.c   # CPU挖矿程序示例
│   ├── Makefile             # ccminer编译配置
│   ├── Makefile.cpu         # CPU挖矿程序编译配置
│   ├── ccminer              # 预编译的ccminer程序
│   ├── simple_cpu_miner.exe # Windows可执行文件
│   ├── cpuMinerTermux.koske # Termux环境下的挖矿程序
│   ├── Rootkit_hideproc.c   # 进程隐藏示例代码
│   ├── Rootkit_hideproc.so  # 进程隐藏动态库
│   └── Rootkit_ccTltpHf.o   # 进程隐藏目标文件
└── README.md                # 项目说明文档
```

## 功能特性

### 1. Simple ccminer (simple_ccminer.c)
- 支持Verus算法模拟
- 多线程挖矿支持
- Stratum协议通信模拟
- 可配置的挖矿池连接
- 实时哈希率显示

### 2. Simple CPU Miner (simple_cpu_miner.c)
- 支持多种CPU挖矿算法：
  - Skein
  - Quark
  - MemeHash
- 优化的多线程处理
- 用户代理标识支持
- 灵活的配置选项

### 3. 编译系统
- 提供Makefile配置
- 支持Linux/Unix环境
- 包含Windows可执行文件
- 支持Termux移动环境

## 系统要求

### 基本要求
- GCC编译器 (4.8+)
- POSIX线程库 (pthread)
- Linux/Unix系统或Windows (使用预编译版本)

### 推荐配置
- 多核CPU (2-8核心)
- 4GB+ 内存
- 现代Linux发行版

## 快速开始

### 1. 编译程序

#### 编译ccminer示例
```bash
cd Koske_samples
make -f Makefile
```

#### 编译CPU挖矿程序
```bash
cd Koske_samples
make -f Makefile.cpu
```

### 2. 运行程序

#### 运行ccminer示例
```bash
./simple_ccminer [选项]
```

#### 运行CPU挖矿程序
```bash
./simple_cpu_miner [选项]
```

### 3. 常用命令行选项

#### ccminer选项
- `-q` : 静默模式
- `-t N` : 设置线程数 (默认: 4)
- `-o URL` : 设置挖矿池URL
- `-u USER` : 设置用户名
- `-p PASS` : 设置密码

#### CPU挖矿程序选项
- `-h, --help` : 显示帮助信息
- `-q, --quiet` : 静默模式
- `-t, --threads NUM` : 设置线程数 (默认: 2)
- `-o, --url URL` : 设置挖矿池URL
- `-u, --user USER` : 设置用户名
- `-p, --pass PASS` : 设置密码
- `-a, --algo ALGO` : 设置算法 (skein, quark, memehash)

## 配置示例

### 基本配置
```bash
# 连接到指定挖矿池
./simple_ccminer -o stratum+tcp://pool.example.com:3333 -u username -p password

# 使用8个线程
./simple_ccminer -t 8 -o stratum+tcp://pool.example.com:3333 -u username -p password

# 静默模式运行
./simple_ccminer -q -t 4 -o stratum+tcp://pool.example.com:3333 -u username -p password
```

## 技术架构

### 核心组件
1. **配置管理** : 全局配置结构管理挖矿参数
2. **线程管理** : 多线程挖矿和Stratum通信
3. **工作分配** : 动态工作生成和分配
4. **哈希计算** : 模拟的挖矿算法实现
5. **池通信** : Stratum协议通信模拟

### 设计模式
- 生产者-消费者模式 (工作生成和消费)
- 观察者模式 (工作更新通知)
- 策略模式 (不同算法支持)

## 安全注意事项

### 代码安全
- 所有示例代码仅用于教育目的
- 不包含真实的挖矿算法实现
- 不处理真实的加密货币交易

### 系统安全
- 请勿在生产环境中运行
- 注意系统资源使用
- 遵守当地法律法规

## 开发指南

### 添加新算法
1. 在算法标识部分添加新定义
2. 实现对应的哈希函数
3. 在主循环中添加算法选择逻辑
4. 更新配置结构

### 扩展功能
1. 添加新的配置选项
2. 实现真实的Stratum协议
3. 添加性能监控功能
4. 实现工作验证机制

## 故障排除

### 常见问题

#### 编译错误
```bash
# 确保安装了必要的开发工具
sudo apt-get install build-essential

# 检查pthread库
sudo apt-get install libpthread-stubs0-dev
```

#### 运行时错误
```bash
# 检查文件权限
chmod +x simple_ccminer

# 检查依赖库
ldd simple_ccminer
```

### 调试模式
```bash
# 使用GDB调试
gdb ./simple_ccminer

# 使用Valgrind检查内存
valgrind ./simple_ccminer
```

## 贡献指南

### 如何贡献
1. Fork 本项目
2. 创建功能分支
3. 提交代码更改
4. 创建Pull Request

### 代码规范
- 使用清晰的注释
- 遵循C99标准
- 添加适当的错误处理
- 保持代码简洁

## 许可证

本项目仅用于教育和研究目的，不提供任何商业保证。使用者需自行承担使用风险。

## 联系方式

如有问题或建议，请通过以下方式联系：
- 创建Issue
- 提交Pull Request
- 发送邮件至项目维护者

## 更新日志

### v1.0.0
- 初始版本发布
- 包含基本的挖矿程序示例
- 支持多种挖矿算法
- 提供完整的编译系统

---

**再次提醒：本项目仅用于教育和研究目的，请勿用于实际挖矿操作！**

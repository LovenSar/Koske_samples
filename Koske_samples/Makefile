CC = gcc
CFLAGS = -Wall -Wextra -std=c99 -O2
LDFLAGS = -lpthread

# 目标文件
TARGET = simple_ccminer
SOURCE = simple_ccminer.c

# 默认目标
all: $(TARGET)

# 编译主程序
$(TARGET): $(SOURCE)
	$(CC) $(CFLAGS) -o $(TARGET) $(SOURCE) $(LDFLAGS)

# 清理生成的文件
clean:
	rm -f $(TARGET)

# 安装（仅作演示）
install:
	@echo "This is a demonstration program and should not be installed."

# 运行程序
run: $(TARGET)
	./$(TARGET)

# 显示帮助信息
help:
	@echo "Simple ccminer - Demonstration Program"
	@echo "======================================"
	@echo "Available targets:"
	@echo "  all     - Build the program (default)"
	@echo "  clean   - Remove generated files"
	@echo "  run     - Build and run the program"
	@echo "  help    - Show this help message"
	@echo ""
	@echo "Usage:"
	@echo "  ./simple_ccminer [options]"
	@echo ""
	@echo "Options:"
	@echo "  -q        Quiet mode"
	@echo "  -t N      Set number of threads (default: 4)"
	@echo "  -o URL    Set pool URL"
	@echo "  -u USER   Set username"
	@echo "  -p PASS   Set password"

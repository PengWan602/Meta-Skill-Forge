# 代码优化器示例库

> 典型问题的审查与优化示例

---

## 示例1：字符串处理安全审查

### 输入代码
```c
void log_message(char *user_input) {
    char buffer[256];
    sprintf(buffer, "User: %s", user_input);
    printf("%s\n", buffer);
}
```

### 审查报告

**🚨 严重问题**

#### 1. 缓冲区溢出风险
```c
sprintf(buffer, "User: %s", user_input);
```
- **问题**：`sprintf` 不检查输出长度，`user_input` 超过 250 字节会导致溢出
- **风险**：内存破坏、潜在代码执行
- **修复**：
```c
snprintf(buffer, sizeof(buffer), "User: %s", user_input);
```

#### 2. NULL 指针未检查
```c
void log_message(char *user_input)
```
- **问题**：未验证 `user_input` 是否为 NULL
- **修复**：
```c
void log_message(char *user_input) {
    if (user_input == NULL) {
        printf("User: (null)\n");
        return;
    }
    // ...
}
```

**💡 优化建议**
- 可直接输出，避免中间缓冲区：
```c
void log_message(char *user_input) {
    if (user_input == NULL) {
        printf("User: (null)\n");
        return;
    }
    printf("User: %s\n", user_input);
}
```

---

## 示例2：内存管理审查

### 输入代码
```c
char* duplicate_string(const char *src) {
    char *dest = malloc(strlen(src) + 1);
    strcpy(dest, src);
    return dest;
}
```

### 审查报告

**🚨 严重问题**

#### 1. malloc 返回值未检查
```c
char *dest = malloc(strlen(src) + 1);
strcpy(dest, src);  // dest 可能是 NULL
```
- **修复**：
```c
char *dest = malloc(strlen(src) + 1);
if (dest == NULL) {
    return NULL;
}
```

#### 2. src 参数未检查
- **修复**：
```c
if (src == NULL) {
    return NULL;
}
```

**✅ 修复后完整代码**
```c
char* duplicate_string(const char *src) {
    if (src == NULL) {
        return NULL;
    }

    size_t len = strlen(src) + 1;
    char *dest = malloc(len);
    if (dest == NULL) {
        return NULL;
    }

    memcpy(dest, src, len);  // 比 strcpy 更高效
    return dest;
}
```

---

## 示例3：循环性能优化

### 输入代码
```c
void matrix_sum(int rows, int cols, int matrix[rows][cols], int *result) {
    for (int j = 0; j < cols; j++)
        for (int i = 0; i < rows; i++)
            result[j] += matrix[i][j];
}
```

### 审查报告

**⚠️ 警告**

#### 1. 缓存不友好的内存访问
```c
for (int j = 0; j < cols; j++)
    for (int i = 0; i < rows; i++)
        result[j] += matrix[i][j];  // 列优先访问
```
- **问题**：C 语言数组按行存储，列优先访问导致大量缓存未命中
- **修复**：交换循环顺序
```c
void matrix_sum(int rows, int cols, int matrix[rows][cols], int *result) {
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++)
            result[j] += matrix[i][j];  // 行优先访问
}
```
- **收益**：缓存命中率提升，性能提升 2-10 倍

**💡 优化建议**

#### 2. 可添加 restrict 关键字
```c
void matrix_sum(int rows, int cols,
                int matrix[rows][cols],
                int *restrict result)
```

---

## 示例4：结构体优化

### 输入代码
```c
struct Packet {
    char type;        // 1 字节
    double timestamp; // 8 字节
    int id;           // 4 字节
    char flags;       // 1 字节
    float value;      // 4 字节
};

// 数组处理
void process_packets(struct Packet *packets, int n) {
    for (int i = 0; i < n; i++) {
        if (packets[i].flags & 0x01) {
            packets[i].value *= 2.0f;
        }
    }
}
```

### 审查报告

**⚠️ 警告**

#### 1. 结构体内存浪费
- 当前大小：32 字节（有 7 字节填充）
- 成员排列：
  ```
  type:     1 + 7 填充
  timestamp: 8
  id:       4
  flags:    1 + 3 填充
  value:    4
  ```

**优化方案**：
```c
struct Packet {
    double timestamp; // 8 字节
    float value;      // 4 字节
    int id;           // 4 字节
    char type;        // 1 字节
    char flags;       // 1 字节 + 2 填充
};
// 总计：24 字节，节省 25%
```

**💡 优化建议**

#### 2. 循环优化
```c
void process_packets(struct Packet *restrict packets, int n) {
    for (int i = 0; i < n; i++) {
        if (packets[i].flags & 0x01) {
            packets[i].value *= 2.0f;
        }
    }
}
```

---

## 示例5：整数溢出检测

### 输入代码
```c
int safe_add(int a, int b, int *result) {
    *result = a + b;
    return 0;
}
```

### 审查报告

**🚨 严重问题**

#### 1. 整数溢出未检测
```c
*result = a + b;  // 可能溢出
```

**修复**：
```c
#include <limits.h>

int safe_add(int a, int b, int *result) {
    if (b > 0 && a > INT_MAX - b) {
        return -1;  // 正溢出
    }
    if (b < 0 && a < INT_MIN - b) {
        return -1;  // 负溢出
    }
    *result = a + b;
    return 0;
}
```

---

## 示例6：完整优化案例

### 输入代码（未优化）
```c
struct Data {
    char active;
    int values[100];
    char status;
};

void process(struct Data *arr, int n) {
    for (int i = 0; i < n; i++) {
        if (arr[i].active == 1) {
            for (int j = 0; j < 100; j++) {
                arr[i].values[j] = arr[i].values[j] * 2 + 1;
            }
        }
    }
}
```

### 审查报告

**⚠️ 警告**

#### 1. 结构体可优化
- 当前：412 字节（1 + 3 填充 + 400 + 1 + 3 填充）
- 优化后：404 字节

```c
struct Data {
    int values[100];  // 400 字节
    char active;      // 1 字节
    char status;      // 1 字节 + 2 填充
};
```

**💡 优化建议**

#### 2. 内层循环优化
```c
for (int j = 0; j < 100; j++) {
    arr[i].values[j] = arr[i].values[j] * 2 + 1;
}
```
- **强度削弱**：乘法改为移位
- **展开**：4 倍展开

#### 3. 添加 restrict 和编译器提示
```c
void process(struct Data *restrict arr, int n) {
    for (int i = 0; i < n; i++) {
        if (likely(arr[i].active == 1)) {
            int *v = arr[i].values;
            int j;
            for (j = 0; j <= 96; j += 4) {
                v[j]   = (v[j]   << 1) + 1;
                v[j+1] = (v[j+1] << 1) + 1;
                v[j+2] = (v[j+2] << 1) + 1;
                v[j+3] = (v[j+3] << 1) + 1;
            }
            for (; j < 100; j++) {
                v[j] = (v[j] << 1) + 1;
            }
        }
    }
}
```

**收益总结**：
- 内存占用：减少 2%
- 运行速度：提升 30-50%（移位 + 展开 + restrict）

---

## 审查流程总结

```
1. 安全性优先 → 2. 性能优化 → 3. 代码质量
   ↓               ↓              ↓
 缓冲区溢出       内存访问        命名规范
 内存泄漏         循环优化        注释完整
 空指针           函数内联        结构清晰
 整数溢出         指针优化
```

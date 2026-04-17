# C 语言代码优化知识库

> 安全性与性能并重的 C 语言最佳实践

---

## 一、安全性审查要点

### 1. 缓冲区溢出防护

| 危险函数 | 安全替代 | 说明 |
|---------|---------|------|
| `strcpy` | `strncpy` / `strlcpy` | 限制复制长度 |
| `strcat` | `strncat` / `strlcat` | 限制拼接长度 |
| `sprintf` | `snprintf` | 限制输出长度 |
| `gets` | `fgets` | 永远不要使用 gets |
| `scanf("%s")` | `scanf("%Ns")` | 指定最大长度 |
| `memcpy` | 检查长度 | 确保目标足够大 |

**示例：**
```c
// ❌ 危险
char buf[100];
strcpy(buf, user_input);

// ✅ 安全
char buf[100];
strncpy(buf, user_input, sizeof(buf) - 1);
buf[sizeof(buf) - 1] = '\0';
```

### 2. 内存安全

**malloc 检查：**
```c
// ❌ 危险
void *ptr = malloc(size);
memcpy(ptr, src, size);  // 可能崩溃

// ✅ 安全
void *ptr = malloc(size);
if (ptr == NULL) {
    // 错误处理
    return -1;
}
```

**释放后置空：**
```c
// ❌ 危险：悬空指针
free(ptr);
// ptr 仍指向已释放内存

// ✅ 安全
free(ptr);
ptr = NULL;
```

### 3. 指针安全

**NULL 检查：**
```c
// ❌ 危险
void process(char *str) {
    int len = strlen(str);  // str 可能是 NULL
}

// ✅ 安全
void process(char *str) {
    if (str == NULL) {
        return;  // 或错误处理
    }
    int len = strlen(str);
}
```

### 4. 整数溢出

**检测溢出：**
```c
// ❌ 可能溢出
int result = a + b;

// ✅ 安全检查
if (b > 0 && a > INT_MAX - b) {
    // 溢出处理
}
int result = a + b;
```

**乘法溢出：**
```c
// ❌ 可能溢出
size_t size = count * elem_size;

// ✅ 安全检查
if (elem_size != 0 && count > SIZE_MAX / elem_size) {
    // 溢出处理
}
size_t size = count * elem_size;
```

### 5. 格式化字符串漏洞

```c
// ❌ 危险：用户输入作为格式字符串
printf(user_input);

// ✅ 安全：固定格式字符串
printf("%s", user_input);
```

---

## 二、性能优化技术

### 1. 内存访问优化

**缓存友好访问：**
```c
// ❌ 缓存不友好（列优先）
for (int j = 0; j < cols; j++)
    for (int i = 0; i < rows; i++)
        sum += matrix[i][j];

// ✅ 缓存友好（行优先）
for (int i = 0; i < rows; i++)
    for (int j = 0; j < cols; j++)
        sum += matrix[i][j];
```

**结构体填充优化：**
```c
// ❌ 12 字节（有填充）
struct Bad {
    char a;      // 1 + 3 填充
    int b;       // 4
    char c;      // 1 + 3 填充
};

// ✅ 8 字节（优化后）
struct Good {
    int b;       // 4
    char a;      // 1
    char c;      // 1 + 2 填充
};
```

### 2. 循环优化

**循环展开：**
```c
// ❌ 原始
for (int i = 0; i < n; i++)
    sum += arr[i];

// ✅ 展开（4倍）
int i;
for (i = 0; i <= n - 4; i += 4) {
    sum += arr[i];
    sum += arr[i+1];
    sum += arr[i+2];
    sum += arr[i+3];
}
for (; i < n; i++)
    sum += arr[i];
```

**强度削弱：**
```c
// ❌ 乘法
int index = i * 8;

// ✅ 移位
int index = i << 3;

// ❌ 乘法索引
for (int i = 0; i < n; i++)
    arr[i * 3] = i;

// ✅ 累加替代
for (int i = 0, idx = 0; i < n; i++, idx += 3)
    arr[idx] = i;
```

### 3. 函数优化

**内联小函数：**
```c
// ❌ 普通函数
int max(int a, int b) {
    return a > b ? a : b;
}

// ✅ 内联
static inline int max(int a, int b) {
    return a > b ? a : b;
}
```

**限制作用域：**
```c
// ✅ 只在当前文件使用
static int helper(int x) {
    return x * 2;
}
```

### 4. 指针优化

**restrict 关键字：**
```c
// ❌ 可能别名
void add(int *a, int *b, int *c, int n) {
    for (int i = 0; i < n; i++)
        c[i] = a[i] + b[i];
}

// ✅ 保证不重叠
void add(int *restrict a, int *restrict b,
         int *restrict c, int n) {
    for (int i = 0; i < n; i++)
        c[i] = a[i] + b[i];
}
```

**指针缓存：**
```c
// ❌ 多次解引用
for (int i = 0; i < n; i++)
    ptr->data[i] = ptr->base + i;

// ✅ 缓存指针
int *data = ptr->data;
int base = ptr->base;
for (int i = 0; i < n; i++)
    data[i] = base + i;
```

### 5. 编译器优化提示

**分支预测：**
```c
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)

if (likely(ptr != NULL)) {
    // 预期经常执行
}

if (unlikely(error != 0)) {
    // 预期很少执行
}
```

**volatile 正确使用：**
```c
// ✅ 正确：硬件寄存器
volatile uint32_t *reg = (uint32_t *)0x40000000;

// ❌ 错误：阻止所有优化
volatile int counter;
```

---

## 三、嵌入式特定优化

### 1. 定点数运算

```c
// ❌ 浮点（无 FPU 时很慢）
float result = 3.14159f * input;

// ✅ 定点 Q15 (3.14159 ≈ 205887)
int32_t result = ((int64_t)205887 * input) >> 15;
```

### 2. 位操作

```c
// ✅ 直接位操作
REGISTER |= (1 << BIT_POS);   // 置位
REGISTER &= ~(1 << BIT_POS);  // 清零
REGISTER ^= (1 << BIT_POS);   // 翻转
```

### 3. DMA 友好

```c
// ✅ DMA 友好：连续、对齐
uint8_t buffer[1024] __attribute__((aligned(4)));

// ❌ DMA 不友好：分散
uint8_t *buffer = malloc(1024);
```

---

## 四、审查检查清单

### 安全性检查
- [ ] 所有缓冲区操作是否检查边界？
- [ ] malloc 返回值是否检查 NULL？
- [ ] 指针解引用前是否检查 NULL？
- [ ] 整数运算是否可能溢出？
- [ ] 格式化字符串是否固定？
- [ ] free 后指针是否置 NULL？
- [ ] 是否有双重释放风险？

### 性能检查
- [ ] 数组访问是否连续？
- [ ] 结构体是否优化填充？
- [ ] 循环是否可以展开？
- [ ] 乘除是否可用移位替代？
- [ ] 小函数是否内联？
- [ ] 指针是否使用 restrict？
- [ ] 是否避免 volatile 滥用？

### 嵌入式检查
- [ ] 是否避免浮点运算？
- [ ] DMA 缓冲区是否对齐？
- [ ] 是否使用位操作替代算术？

---

## 五、参考资源

- CERT C 编码标准：https://wiki.sei.cmu.edu/confluence/display/c/
- MISRA C 指南
- GCC 优化选项：https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
- ARM Cortex-M 优化指南

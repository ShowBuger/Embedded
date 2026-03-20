# ACM 模式输入格式处理指南

> 适用于嵌入式/C++ 笔试场景，覆盖牛客网常见输入格式

---

## 目录

1. [单个整数 / 浮点数](#1-单个整数--浮点数)
2. [多个整数（空格分隔）](#2-多个整数空格分隔)
3. [多行整数](#3-多行整数)
4. [数组 `[n1,n2,n3]`](#4-数组-n1n2n3)
5. [字符串](#5-字符串)
6. [多组测试用例](#6-多组测试用例)
7. [二维数组 `[[1,2],[3,4]]`](#7-二维数组-1234)
8. [键值对 / Map](#8-键值对--map)
9. [树结构（层序）](#9-树结构层序)
10. [链表](#10-链表)
11. [图（邻接表 / 边列表）](#11-图邻接表--边列表)
12. [混合输入](#12-混合输入)
13. [常用模板速查](#13-常用模板速查)

---

## 1. 单个整数 / 浮点数

### 输入示例
```
42
```
```
3.14
```

### C++ 处理
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    // 浮点数
    double d;
    cin >> d;

    cout << n << " " << d << endl;
    return 0;
}
```

### C 处理
```c
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    double d;
    scanf("%lf", &d);

    printf("%d %.2f\n", n, d);
    return 0;
}
```

---

## 2. 多个整数（空格分隔）

### 输入示例
```
3 5 7 2 1
```
或先给数量再给数据：
```
5
3 5 7 2 1
```

### C++ 处理
```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    for (int x : arr) cout << x << " ";
    return 0;
}
```

### C 处理
```c
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    int arr[1000];
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

---

## 3. 多行整数

### 输入示例（不知道行数，读到EOF）
```
1 2 3
4 5 6
7 8 9
```

### C++ 处理
```cpp
#include <iostream>
#include <vector>
#include <sstream>
#include <string>
using namespace std;

int main() {
    string line;
    vector<vector<int>> matrix;

    while (getline(cin, line)) {
        if (line.empty()) continue;
        vector<int> row;
        istringstream ss(line);
        int x;
        while (ss >> x) {
            row.push_back(x);
        }
        matrix.push_back(row);
    }

    for (auto& row : matrix) {
        for (int x : row) cout << x << " ";
        cout << "\n";
    }
    return 0;
}
```

---

## 4. 数组 `[n1,n2,n3]`

### 输入示例
```
[1,2,3,4,5]
```
```
[-3,0,7,-1,2]
```

### C++ 处理（推荐）
```cpp
#include <iostream>
#include <vector>
#include <string>
#include <sstream>
using namespace std;

int main() {
    string s;
    cin >> s;

    // 去掉 '[' 和 ']'
    s = s.substr(1, s.size() - 2);  // "1,2,3,4,5"

    vector<int> arr;
    stringstream ss(s);
    string token;

    while (getline(ss, token, ',')) {
        if (!token.empty()) {
            arr.push_back(stoi(token));  // 自动处理负数
        }
    }

    for (int x : arr) cout << x << " ";
    return 0;
}
```

### C 处理
```c
#include <stdio.h>
#include <string.h>

int main() {
    char buf[10240];
    scanf("%s", buf);

    int arr[10000], cnt = 0;
    int i = 1;  // 跳过 '['

    while (buf[i] != ']' && buf[i] != '\0') {
        if (buf[i] == ',') { i++; continue; }

        int sign = 1, num = 0;
        if (buf[i] == '-') { sign = -1; i++; }
        while (buf[i] >= '0' && buf[i] <= '9') {
            num = num * 10 + (buf[i] - '0');
            i++;
        }
        arr[cnt++] = sign * num;
    }

    for (int j = 0; j < cnt; j++) printf("%d ", arr[j]);
    return 0;
}
```

---

## 5. 字符串

### 5.1 单个单词（无空格）
```
hello
```
```cpp
string s;
cin >> s;
```

### 5.2 含空格的整行字符串
```
hello world foo bar
```
```cpp
string s;
getline(cin, s);  // 注意：前面如有 cin>>，需要先 cin.ignore()
```

### 5.3 多行字符串，读到 EOF
```
abc
def
ghi
```
```cpp
string line;
while (getline(cin, line)) {
    // 处理每一行
}
```

### 5.4 字符串数组 `["abc","def","ghi"]`
```
["abc","def","ghi"]
```
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

int main() {
    string s;
    cin >> s;
    // 去掉外层 '[' ']'
    s = s.substr(1, s.size() - 2);

    vector<string> arr;
    bool inQuote = false;
    string cur;

    for (char c : s) {
        if (c == '"') {
            inQuote = !inQuote;
        } else if (c == ',' && !inQuote) {
            arr.push_back(cur);
            cur = "";
        } else {
            cur += c;
        }
    }
    if (!cur.empty()) arr.push_back(cur);

    for (auto& str : arr) cout << str << "\n";
    return 0;
}
```

---

## 6. 多组测试用例

### 6.1 先给 T，再给 T 组数据
```
3
5
1 2 3 4 5
3
7 8 9
4
1 1 1 1
```
```cpp
int T;
cin >> T;
while (T--) {
    int n;
    cin >> n;
    vector<int> arr(n);
    for (int i = 0; i < n; i++) cin >> arr[i];
    // 处理...
}
```

### 6.2 读到 EOF（不告诉你有几组）
```
1 2
3 4
5 6
```
```cpp
int a, b;
while (cin >> a >> b) {
    // 处理每组
}
```

### 6.3 C 语言读到 EOF
```c
int a, b;
while (scanf("%d %d", &a, &b) == 2) {
    // 处理每组
}
```

### 6.4 以特殊值结束（如 0 0）
```
1 2
3 4
0 0
```
```cpp
int a, b;
while (cin >> a >> b && (a || b)) {
    // 处理
}
```

---

## 7. 二维数组 `[[1,2],[3,4]]`

### 输入示例
```
[[1,2,3],[4,5,6],[7,8,9]]
```

### C++ 处理
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

int main() {
    string s;
    cin >> s;

    vector<vector<int>> matrix;
    vector<int> row;
    string num = "";

    for (char c : s) {
        if (c == '[' || c == ' ') continue;
        else if (c >= '0' && c <= '9' || c == '-') {
            num += c;
        } else if (c == ',' || c == ']') {
            if (!num.empty()) {
                row.push_back(stoi(num));
                num = "";
            }
            if (c == ']' && !row.empty()) {
                matrix.push_back(row);
                row.clear();
            }
        }
    }

    for (auto& r : matrix) {
        for (int x : r) cout << x << " ";
        cout << "\n";
    }
    return 0;
}
```

---

## 8. 键值对 / Map

### 输入示例
```
{"a":1,"b":2,"c":3}
```

### C++ 处理
```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main() {
    string s;
    cin >> s;

    map<string, int> mp;
    string key, val;
    bool inKey = false, inVal = false;

    for (int i = 0; i < (int)s.size(); i++) {
        char c = s[i];
        if (c == '"') {
            if (!inKey && !inVal) { inKey = true; key = ""; }
            else if (inKey) inKey = false;
        } else if (c == ':') {
            inVal = true; val = "";
        } else if ((c == ',' || c == '}') && inVal) {
            mp[key] = stoi(val);
            inVal = false;
        } else if (inKey) {
            key += c;
        } else if (inVal && (isdigit(c) || c == '-')) {
            val += c;
        }
    }

    for (auto& [k, v] : mp) cout << k << "=" << v << "\n";
    return 0;
}
```

---

## 9. 树结构（层序）

### 输入示例（LeetCode 风格，`null` 表示空节点）
```
[1,2,3,null,null,4,5]
```

### C++ 处理
```cpp
#include <iostream>
#include <vector>
#include <string>
#include <queue>
#include <sstream>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(const string& s) {
    string inner = s.substr(1, s.size() - 2);
    if (inner.empty()) return nullptr;

    vector<string> tokens;
    stringstream ss(inner);
    string token;
    while (getline(ss, token, ',')) tokens.push_back(token);

    if (tokens[0] == "null") return nullptr;
    TreeNode* root = new TreeNode(stoi(tokens[0]));
    queue<TreeNode*> q;
    q.push(root);

    int i = 1;
    while (!q.empty() && i < (int)tokens.size()) {
        TreeNode* node = q.front(); q.pop();

        if (i < (int)tokens.size() && tokens[i] != "null") {
            node->left = new TreeNode(stoi(tokens[i]));
            q.push(node->left);
        }
        i++;

        if (i < (int)tokens.size() && tokens[i] != "null") {
            node->right = new TreeNode(stoi(tokens[i]));
            q.push(node->right);
        }
        i++;
    }
    return root;
}

int main() {
    string s;
    cin >> s;
    TreeNode* root = buildTree(s);
    // 使用 root...
    return 0;
}
```

---

## 10. 链表

### 输入示例
```
[1,2,3,4,5]
```
```
1->2->3->4->5
```

### C++ 处理（`[1,2,3,4,5]` 格式）
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* buildList(const string& s) {
    string inner = s.substr(1, s.size() - 2);
    stringstream ss(inner);
    string token;

    ListNode dummy(0);
    ListNode* cur = &dummy;

    while (getline(ss, token, ',')) {
        cur->next = new ListNode(stoi(token));
        cur = cur->next;
    }
    return dummy.next;
}

int main() {
    string s;
    cin >> s;
    ListNode* head = buildList(s);

    // 打印链表
    for (ListNode* p = head; p; p = p->next) {
        cout << p->val;
        if (p->next) cout << "->";
    }
    return 0;
}
```

### C++ 处理（`1->2->3` 格式）
```cpp
ListNode* buildListArrow(const string& s) {
    ListNode dummy(0);
    ListNode* cur = &dummy;
    size_t i = 0;
    while (i < s.size()) {
        string num;
        while (i < s.size() && s[i] != '-') num += s[i++];
        if (i < s.size()) i += 2;  // 跳过 "->"
        cur->next = new ListNode(stoi(num));
        cur = cur->next;
    }
    return dummy.next;
}
```

---

## 11. 图（邻接表 / 边列表）

### 11.1 边列表输入（无权）
```
4 5
0 1
0 2
1 3
2 3
3 0
```
（n 个节点，m 条边，然后 m 行每行两个节点）

```cpp
int n, m;
cin >> n >> m;

vector<vector<int>> adj(n);
for (int i = 0; i < m; i++) {
    int u, v;
    cin >> u >> v;
    adj[u].push_back(v);
    adj[v].push_back(u);  // 无向图，有向图删此行
}
```

### 11.2 带权边
```
4 4
0 1 3
1 2 5
2 3 2
0 3 8
```
```cpp
vector<vector<pair<int,int>>> adj(n);
for (int i = 0; i < m; i++) {
    int u, v, w;
    cin >> u >> v >> w;
    adj[u].push_back({v, w});
    adj[v].push_back({u, w});
}
```

### 11.3 邻接矩阵输入
```
4
0 1 0 1
1 0 1 0
0 1 0 1
1 0 1 0
```
```cpp
int n;
cin >> n;
vector<vector<int>> graph(n, vector<int>(n));
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        cin >> graph[i][j];
```

---

## 12. 混合输入

### 数组 + 整数
```
[1,2,3,4,5]
3
```
```cpp
string s;
int k;
cin >> s >> k;
// 分别解析 s 和使用 k
```

### 字符串 + 数组
```
abcde
[0,2,4]
```
```cpp
string word, arr;
cin >> word >> arr;
// 分别解析...
```

### 整数 + 两个数组
```
3
[1,2,3]
[4,5,6]
```
```cpp
int n;
string s1, s2;
cin >> n >> s1 >> s2;
```

---

## 13. 常用模板速查

### 一维数组 `[...]` → vector（封装成函数）
```cpp
vector<int> parseArray(const string& s) {
    vector<int> res;
    string inner = s.substr(1, s.size() - 2);
    stringstream ss(inner);
    string token;
    while (getline(ss, token, ','))
        if (!token.empty()) res.push_back(stoi(token));
    return res;
}
```

### 读取整行后解析空格分隔整数
```cpp
string line;
getline(cin, line);
istringstream ss(line);
int x;
vector<int> arr;
while (ss >> x) arr.push_back(x);
```

### ⚠️ cin 和 getline 混用（高频坑）
```cpp
int n;
cin >> n;
cin.ignore();        // 必须！清除残留换行符
string line;
getline(cin, line);  // 否则读到空行
```

### 快速读入（大数据量时使用）
```cpp
// 放在 main() 开头，cin 速度提升 5~10 倍
ios::sync_with_stdio(false);
cin.tie(nullptr);
```

---

## 总结对照表

| 输入格式 | 示例 | 推荐解法 |
|---|---|---|
| 单整数 | `42` | `cin >> n` |
| 空格分隔 | `1 2 3` | `cin >> a >> b >> c` |
| 一维数组 | `[1,2,3]` | `substr` + `stringstream` |
| 二维数组 | `[[1,2],[3,4]]` | 逐字符解析 |
| 字符串数组 | `["a","b","c"]` | 引号状态机 |
| 含空格字符串 | `hello world` | `getline` |
| 多组到EOF | 无固定组数 | `while(cin >> ...)` |
| 树（层序） | `[1,2,null,3]` | BFS 建树 |
| 链表 | `[1,2,3]` | 顺序建链 |
| 图（边列表） | `n m` + `u v` | 邻接表 |
| 键值对 | `{"a":1}` | 状态机解析 |

---

> **提示**：牛客网笔试 80% 的输入是「先给 n，再给 n 个数」或直接 EOF 多组，`[...]` 格式在大厂笔试中偶尔出现。建议把**一维数组解析**和 **EOF 多组**两个模板背熟即可应对大多数场景。

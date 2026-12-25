# P9271 [CEOI 2013] 停车场 / Splot

本题我认为是一道难度较大的题（~~蒟蒻做了一周~~）。

## 题目分析

题目给了一个 splot 编码串，要求往里面尽量多地塞车，同时保证每辆车都能通过空位走到出口。splot 是一个递归定义的串并联图，只有三种节点：叶子 `L`（单个车位）、串联 `S`（首尾相接）、并联 `P`（首尾分别合并）。每个车位初始是 `o`（空）或 `x`（已占用），输入保证初始的车都不被阻挡。

输出两行：第一行是最多能新增多少辆车，第二行是停放后的完整编码。

这题比较麻烦的地方在于：splot 是递归嵌套的，得先把编码解析成树，然后在树上做 DP。

## 状态设计（重难点）

对每个子图，我考虑它的源点到汇点之间的「连通性」，我定义了 $5$ 种状态：

- FORWARD：能从源走到汇，且两端都空。
- BACKWARD：能从汇走到源，且两端都空。
- BOTH：双向都能走，两端都空。
- THROUGH：两端之间有一条通路，但源或汇可能被占了（只要中间有路就行）。
- NONE：不连通，两端都空。

一开始容易漏掉的是 THROUGH 和 BOTH 的区别。THROUGH 不要求两端空，只要求「中间有路」，这在串联的时候特别有用——比如左边 FORWARD 到中间、中间被占但右边还能走，这时整体算 THROUGH 就行。

## DP 思路

定义 `dp[node][f]` 为节点 `node` 在状态 `f` 下能停的最多车数。自底向上算，每个节点枚举所有合法的子状态组合取最大值，同时记录选了哪条规则（`how[f]` 存行号），方便后面回溯构造方案。

### 叶子节点

- 状态是 FORWARD / BACKWARD / BOTH：车位必须空着，贡献 $1$ 辆车。
- 状态是 THROUGH / NONE：如果输入是 `x` 则非法（$-\infty$），如果是 `o` 则贡献 $0$。

### 串联节点 S

左子图的汇点就是右子图的源点，中间这个点状态必须一致。枚举所有合法的 $(f, f_L, f_R)$ 三元组，取 $dp[L][f_L] + dp[R][f_R]$ 的最大值。具体哪些组合合法见下面的 `S_RULE` 表。

### 并联节点 P

并联会新增一个源点 $s$ 和一个汇点 $t$，这两个点可以停也可以不停（$0$ 或 $1$）。枚举 $(s', t', f_L, f_R)$ 四元组，取 $dp[L][f_L] + dp[R][f_R] + s' + t'$ 的最大值。注意如果输入里 $s$ 或 $t$ 已经是 `x`，新状态不能改成空。

## 转移规则表

这两个表是手推出来的，涵盖了所有合法的情况。

### 串联规则 `S_RULE`

| $f$ | $f_L$ | $f_R$ |
| :---: | :---: | :---: |
| FORWARD | FORWARD | NONE |
| FORWARD | THROUGH | FORWARD |
| BACKWARD | NONE | BACKWARD |
| BACKWARD | BACKWARD | THROUGH |
| BOTH | FORWARD | BACKWARD |
| BOTH | BOTH | THROUGH |
| BOTH | THROUGH | BOTH |
| THROUGH | THROUGH | THROUGH |
| NONE | NONE | NONE |

### 并联规则 `P_RULE`

| $f$ | $s'$ | $t'$ | $f_L$ | $f_R$ |
| :---: | :---: | :---: | :---: | :---: |
| FORWARD | $1$ | $0$ | NONE | NONE |
| FORWARD | $0$ | $0$ | FORWARD | FORWARD |
| FORWARD | $0$ | $0$ | THROUGH | BOTH |
| FORWARD | $0$ | $0$ | BOTH | THROUGH |
| FORWARD | $0$ | $1$ | THROUGH | FORWARD |
| FORWARD | $0$ | $1$ | FORWARD | THROUGH |
| BACKWARD | $0$ | $1$ | NONE | NONE |
| BACKWARD | $0$ | $0$ | BACKWARD | BACKWARD |
| BACKWARD | $0$ | $0$ | THROUGH | BOTH |
| BACKWARD | $0$ | $0$ | BOTH | THROUGH |
| BACKWARD | $1$ | $0$ | THROUGH | BACKWARD |
| BACKWARD | $1$ | $0$ | BACKWARD | THROUGH |
| BOTH | $1$ | $1$ | NONE | NONE |
| BOTH | $1$ | $0$ | BACKWARD | BACKWARD |
| BOTH | $0$ | $1$ | FORWARD | FORWARD |
| BOTH | $0$ | $0$ | BOTH | BOTH |
| THROUGH | $0$ | $0$ | THROUGH | BOTH |
| THROUGH | $0$ | $0$ | BOTH | THROUGH |
| NONE | $0$ | $0$ | NONE | NONE |

## 重构方案

DP 算完后，从根节点以 FORWARD 状态开始回溯（因为整个停车场要求从源到汇能走通）：

- 叶子：根据 `f` 决定填 `x` 还是 `o`。
- 串联：查 `how[f]` 拿到行号，按 `S_RULE` 表回溯左右子树。
- 并联：查 `how[f]` 拿到行号，按 `P_RULE` 表更新源/汇，再回溯左右子树。

回溯完再递归输出编码串即可。

## 实现细节（不可以出错）

解析部分直接递归读字符串，遇到 `o` / `x` 建叶子，遇到 `S` 读两个子节点和 `#`，遇到 `P` 读源点、`|`、左子图、右子图、`|`、汇点、`#`。注意 `#` 和 `|` 的位置不要搞错，否则嵌套深了会全乱。

dp 时用 `memset` 把 `dp` 初始化为 `-1`，代表未计算状态。叶子节点单独处理，非叶子节点按规则表枚举。

时间复杂度 $O(n)$，每个节点最多枚举几十条规则，总节点数 $n \le 10^6$ 能过。

## 献上代码

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <cstring>
using namespace std;

enum FunctionType {
    FORWARD, BACKWARD, BOTH, THROUGH, NONE
};

struct Node {
    char type;
    int source, sink;
    int left, right;
    int dp[5];
    int how[5];
    
    Node() : type(0), source(-1), sink(-1), left(-1), right(-1) {
        memset(dp, -1, sizeof(dp));
        memset(how, -1, sizeof(how));
    }
};

vector<Node> nodes;
string s;

const int NEG = -100000000;

const int S_RULE[10][3] = {
    {FORWARD,  FORWARD,  NONE   },
    {FORWARD,  THROUGH,  FORWARD},
    {BACKWARD, NONE,     BACKWARD},
    {BACKWARD, BACKWARD, THROUGH},
    {BOTH,     FORWARD,  BACKWARD},
    {BOTH,     BOTH,     THROUGH},
    {BOTH,     THROUGH,  BOTH   },
    {THROUGH,  THROUGH,  THROUGH},
    {NONE,     NONE,     NONE   },
    {-1, -1, -1}
};

const int P_RULE[20][5] = {
    {FORWARD,  1, 0, NONE,     NONE    },
    {FORWARD,  0, 0, FORWARD,  FORWARD },
    {FORWARD,  0, 0, THROUGH,  BOTH    },
    {FORWARD,  0, 0, BOTH,     THROUGH },
    {FORWARD,  0, 1, THROUGH,  FORWARD },
    {FORWARD,  0, 1, FORWARD,  THROUGH },
    {BACKWARD, 0, 1, NONE,     NONE    },
    {BACKWARD, 0, 0, BACKWARD, BACKWARD},
    {BACKWARD, 0, 0, THROUGH,  BOTH    },
    {BACKWARD, 0, 0, BOTH,     THROUGH },
    {BACKWARD, 1, 0, THROUGH,  BACKWARD},
    {BACKWARD, 1, 0, BACKWARD, THROUGH },
    {BOTH,     1, 1, NONE,     NONE    },
    {BOTH,     1, 0, BACKWARD, BACKWARD},
    {BOTH,     0, 1, FORWARD,  FORWARD },
    {BOTH,     0, 0, BOTH,     BOTH    },
    {THROUGH,  0, 0, THROUGH,  BOTH    },
    {THROUGH,  0, 0, BOTH,     THROUGH },
    {NONE,     0, 0, NONE,     NONE    },
    {-1, -1, -1, -1, -1}
};

int parse(int& pos) {
    if (pos >= (int)s.size()) {
        nodes.emplace_back();
        return (int)nodes.size() - 1;
    }
    
    char c = s[pos++];
    if (c == 'o' || c == 'x') {
        nodes.emplace_back();
        int idx = (int)nodes.size() - 1;
        Node& node = nodes[idx];
        node.type = 'L';
        node.source = (c == 'x' ? 1 : 0);
        node.sink = (c == 'x' ? 1 : 0);
        return idx;
    }
    
    if (c == 'S') {
        nodes.emplace_back();
        int idx = (int)nodes.size() - 1;
        Node& node = nodes[idx];
        node.type = 'S';
        int l = parse(pos);
        int r = parse(pos);
        if (pos < (int)s.size() && s[pos] == '#') pos++;
        node.left = l;
        node.right = r;
        return idx;
    }
    
    if (c == 'P') {
        nodes.emplace_back();
        int idx = (int)nodes.size() - 1;
        Node& node = nodes[idx];
        node.type = 'P';
        char sourceChar = s[pos++];
        node.source = (sourceChar == 'x' ? 1 : 0);
        if (pos < (int)s.size() && s[pos] == '|') pos++;
        int l = parse(pos);
        int r = parse(pos);
        if (pos < (int)s.size() && s[pos] == '|') pos++;
        char sinkChar = s[pos++];
        node.sink = (sinkChar == 'x' ? 1 : 0);
        if (pos < (int)s.size() && s[pos] == '#') pos++;
        node.left = l;
        node.right = r;
        return idx;
    }
    
    return parse(pos);
}

int getResult(int idx, int f) {
    Node& node = nodes[idx];
    if (node.dp[f] != -1) return node.dp[f];
    
    if (node.type == 'L') {
        if (f == FORWARD || f == BACKWARD || f == BOTH) {
            return node.dp[f] = 1;
        } else {
            if (node.source == 1) return node.dp[f] = NEG;
            else return node.dp[f] = 0;
        }
    }
    
    if (node.type == 'S') {
        int best = NEG;
        for (int l = 0; S_RULE[l][0] != -1; l++) {
            if (S_RULE[l][0] != f) continue;
            int leftVal = getResult(node.left, S_RULE[l][1]);
            int rightVal = getResult(node.right, S_RULE[l][2]);
            if (leftVal == NEG || rightVal == NEG) continue;
            int total = leftVal + rightVal;
            if (total > best) { best = total; node.how[f] = l; }
        }
        return node.dp[f] = best;
    }
    
    if (node.type == 'P') {
        int best = NEG;
        for (int l = 0; P_RULE[l][0] != -1; l++) {
            if (P_RULE[l][0] != f) continue;
            int news = P_RULE[l][1], newt = P_RULE[l][2];
            if ((node.source == 1 && news == 0) || (node.sink == 1 && newt == 0))
                continue;
            int leftVal = getResult(node.left, P_RULE[l][3]);
            int rightVal = getResult(node.right, P_RULE[l][4]);
            if (leftVal == NEG || rightVal == NEG) continue;
            int total = leftVal + rightVal + news + newt;
            if (total > best) { best = total; node.how[f] = l; }
        }
        return node.dp[f] = best;
    }
    
    return NEG;
}

void reconstruct(int idx, int f) {
    Node& node = nodes[idx];
    
    if (node.type == 'L') {
        if (f == FORWARD || f == BACKWARD || f == BOTH)
            node.source = node.sink = 1;
        else
            node.source = node.sink = 0;
        return;
    }
    
    if (node.type == 'S') {
        int l = node.how[f];
        reconstruct(node.left, S_RULE[l][1]);
        reconstruct(node.right, S_RULE[l][2]);
        return;
    }
    
    if (node.type == 'P') {
        int l = node.how[f];
        node.source = P_RULE[l][1];
        node.sink = P_RULE[l][2];
        reconstruct(node.left, P_RULE[l][3]);
        reconstruct(node.right, P_RULE[l][4]);
        return;
    }
}

void buildString(int idx, string& sb) {
    Node& node = nodes[idx];
    
    if (node.type == 'L') {
        sb += (node.source == 1 ? 'x' : 'o');
        return;
    }
    if (node.type == 'S') {
        sb += 'S';
        buildString(node.left, sb);
        buildString(node.right, sb);
        sb += '#';
        return;
    }
    if (node.type == 'P') {
        sb += 'P';
        sb += (node.source == 1 ? 'x' : 'o');
        sb += '|';
        buildString(node.left, sb);
        buildString(node.right, sb);
        sb += '|';
        sb += (node.sink == 1 ? 'x' : 'o');
        sb += '#';
        return;
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin >> s;
    
    nodes.reserve(s.size() + 10);
    int pos = 0;
    int root = parse(pos);
    
    int best = getResult(root, FORWARD);
    reconstruct(root, FORWARD);
    
    string result;
    buildString(root, result);
    
    cout << best << "\n" << result << "\n";
    return 0;
}
```

如果该题解对你有帮助，请留下一个赞吧。

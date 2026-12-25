# [P17487 狱符「狱炎灯笼迷宫」题解](https://www.luogu.com.cn/problem/P17487)

### 前言

赛时拉了坨大的，只拿了 $15$ 分。

不过这题赛时骗分其实挺简单，正解也不算特别离谱，只是可能有点难调而已。核心就是把题目的“前缀和”不断展开，然后发现最后会变成一个二项式系数。

接下来分别讲一下骗分和正解。

### 题目要求

给一个 $n\times n$ 的 $01$ 矩阵 $F$，每轮做一次二维前缀和：

$$
f_{k,i,j}=\left(\sum_{a=0}^i\sum_{b=0}^j f_{k-1,a,b}\right)\bmod 2
$$

多次询问 $(k,i,j)$，求 $f_{k,i,j}$。

### 赛时骗分

Subtask 5 里只有 $F_{0,0}=1$，其它全是 $0$。

先看一维。如果初始只有第 $0$ 位是 $1$，做 $k$ 次前缀和之后第 $i$ 位就是：

$$
\binom{i+k-1}{i}\bmod2
$$

二维直接拆开：

$$
f_{k,i,j}=
\binom{i+k-1}{i}\binom{j+k-1}{j}\bmod2
$$

套 Lucas 定理。模 $2$ 下：

$$
\binom{i+k-1}{i}\equiv1\pmod2
\iff i\&(k-1)=0
$$

所以 $f_{k,i,j}=1$ 当且仅当

$$
(i\&(k-1))=0\ \text{且}\ (j\&(k-1))=0
$$

$15$ 分到手。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n;
void init(vector<vector<bool> > F, int x) {
    n = x;
}
vector<bool> query(vector<array<int,3> > ask) {
    vector<bool> ans(ask.size());
    for (int i = 0; i < (int)ask.size(); ++i) {
        int k = ask[i][0], x = ask[i][1], y = ask[i][2];
        if (k == 0) {
            ans[i] = (x == 0 && y == 0);
        }
        else {
            int t = k - 1;
            ans[i] = ((x & t) == 0 && (y & t) == 0);
        }
    }
    return ans;
}
```

### 正解

上面那个结论其实可以推广到任意初始矩阵。

#### 展开前缀和

一维的情况：初始数组 $F_0$，做 $k$ 次前缀和，有

$$
F_k(i)=\sum_{a=0}^i \binom{i-a+k-1}{i-a}F_0(a)\pmod 2
$$

二维就是把两个方向乘起来：

$$
f_{k,i,j}=
\bigoplus_{a=0}^i\bigoplus_{b=0}^j
F_{a,b}\,
\binom{i-a+k-1}{i-a}
\binom{j-b+k-1}{j-b}
$$

模 $2$ 下加法就是异或。

#### Lucas 定理化简

还是用那个结论：

$$
\binom{x+k-1}{x}\equiv 1\pmod 2
\iff x\&(k-1)=0
$$

所以

$$
f_{k,i,j}=
\bigoplus_{\substack{0\le a\le i\\0\le b\le j\\
(i-a)\&(k-1)=0\\
(j-b)\&(k-1)=0}}
F_{a,b}
$$

记 $mask=k-1$，问题变成：求所有满足 $(i-a)\&mask=0$ 且 $(j-b)\&mask=0$ 的 $F_{a,b}$ 的异或和。

#### 条件到底什么意思

$(i-a)\&mask=0$ 就是说：$mask$ 里为 $1$ 的那些二进制位上，$i-a$ 必须是 $0$。因为 $a\le i$，这相当于：

- $mask$ 为 $1$ 的位上，$a$ 和 $i$ 一模一样；
- $mask$ 为 $0$ 的位上，$a$ 可以是 $i$ 的任意子集，也就是把 $i$ 的某些 $1$ 改成 $0$。

$b$ 和 $j$ 同理。

所以固定 $mask$ 之后，答案就是：把 $mask$ 为 $1$ 的位固定住，$mask$ 为 $0$ 的位做子集异或和。

#### 怎么做

$n$ 不大，把所有 $mask$ 的答案预处理出来就行。

先把矩阵补零到 $2^B\times 2^B$，$B$ 取 $n$ 的二进制位数。然后对每一位做一次二维 SOS DP（子集异或和）：如果当前数第 $p$ 位是 $1$，就异或上第 $p$ 位是 $0$ 的那个位置的值。

做完以后所有 $mask$ 的结果就都有了，查询 $O(1)$。

复杂度 $O(B\cdot 2^{2B})$。

# P5987 [PA2019] Terytoria 题解

## 题目大意

[题意不易描述所以给个传送门。](https://www.luogu.com.cn/problem/P5987)

## 题解

因为我模拟赛赛时没想出来所以我来写篇题解。

手玩一下或者感性理解一下可以发现，横纵坐标可以分开考虑。

分开后横纵是一样的处理方法，只讲横着的。

值域较大，先对坐标进行离散化。

我们将所有端点都称作关键点，那么每两个相邻的关键点会夹出一个线段。我们对于每一个线段，直接考虑如果要让这个线段产生贡献，所有矩形的选择情况。把所有矩形的选择情况哈希一下。

我们对于每一种所有矩形的选择情况，会有很多线段，这种情况产生的贡献就是这些线段长度的和。我们选一个长度最大的。

横纵都选出的长度最大的，相乘就是答案。

考虑怎么实现上述过程。

如果每一条线段都枚举所有矩形，显然时间复杂度过不去，所以对于每一个关键点，预处理出这个关键点会有哪些矩形的选择情况会变。这个是 $O(n)$ 的。然后再从左往右枚举关键点，初始哈希值为 $0$，枚举到一个关键点直接让哈希值加上当前关键点的哈希值。这也是 $O(n)$ 的。

所以复杂度瓶颈在离散化的排序，$O(n \log n)$。但是后面的实现常数也不小。

实现不是很难，就不再细讲了。

## 代码

```
#include <bits/stdc++.h>
#define int unsigned long long
using namespace std;

inline int read() {
    int x = 0, s = 1;
    char ch = getchar();
    while(ch < '0' || ch > '9') {
        if(ch == '-')
            s = -s;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9') {
        x = (x << 3) + (x << 1) + ch - '0';
        ch = getchar();
    }
    return x * s;
}

void write(int x) {
    if(x > 9)
        write(x / 10);
    putchar(x % 10 + 48);
}

const int M = 1000005;
const int base = 13331;
int n, X, Y, w1[M], w2[M], len1, len2, has[M], cur, maxn1, maxn2, vec1[M << 1], vec2[M << 1];
pair<int, int> hang[M], lie[M];
unordered_map<int, int> mp;

inline void pre() {
    has[0] = 1;
    for(int i = 1; i <= n; ++ i)
        has[i] = has[i - 1] * base;
}

signed main() {
    n = read();
    X = read();
    Y = read();
    pre();
    for(int i = 1; i <= n; ++ i) {
        hang[i].first = read();
        lie[i].first = read();
        hang[i].second = read();
        lie[i].second = read();
        w1[++ len1] = hang[i].first;
        w1[++ len1] = hang[i].second;
        w2[++ len2] = lie[i].first;
        w2[++ len2] = lie[i].second;
    }
    w1[++ len1] = X;
    w2[++ len2] = Y;
    stable_sort(w1 + 1, w1 + 1 + len1);
    stable_sort(w2 + 1, w2 + 1 + len2);
    len1 = unique(w1 + 1, w1 + 1 + len1) - w1 - 1;
    len2 = unique(w2 + 1, w2 + 1 + len2) - w2 - 1;
    for(int i = 1; i <= n; ++ i) {
        hang[i].first = lower_bound(w1 + 1, w1 + 1 + len1, hang[i].first) - w1;
        hang[i].second = lower_bound(w1 + 1, w1 + 1 + len1, hang[i].second) - w1;
        lie[i].first = lower_bound(w2 + 1, w2 + 1 + len2, lie[i].first) - w2;
        lie[i].second = lower_bound(w2 + 1, w2 + 1 + len2, lie[i].second) - w2;
        vec1[hang[i].first] += has[i];
        vec1[hang[i].second] -= has[i];
        vec2[lie[i].first] += has[i];
        vec2[lie[i].second] -= has[i];
    }
    for(int i = 1; i <= len1; ++ i) {
        mp[cur] += w1[i] - w1[i - 1];
        maxn1 = max(maxn1, mp[cur]);
        cur += vec1[i];
    }
    mp.clear();
    for(int i = 1; i <= len2; ++ i) {
        mp[cur] += w2[i] - w2[i - 1];
        maxn2 = max(maxn2, mp[cur]);
        cur += vec2[i];
    }
    write(maxn1 * maxn2);
}
```

### 题意

给定 $N$ 个点和某些点的度数 $D_i$，求可能的树数量。

### 解析

显然，这题有弱化版 [[HNOI2004] 树的计数](https://www.luogu.com.cn/problem/P2290)。而弱化版的式子就是我们的预备知识。一个无向连通图在给定度数情况下的生成树数量为：

$$
\frac{(n-2)!}{\prod_{i=1}^n(D_i-1)!}
$$

Prufer 序列证明即可。上式中的 $n-2$ 实际上可写作 $\sum_{i=1}^n(D_i-1)$，但由 Prufer 序列的性质得，每个点在序列中出现度数减一次，所以上面两项是相等的。

---

那么回到本题中。本题只给了部分点的度数。设给了 $k$ 个点的度数 $D_i$（此后均不考虑 $-1$ 的情况，$D$ 序列长度为 $k$）。那么这 $k$ 个点的情况我们仍能套用预备公式，但要注意 $k$ 个点并不是 Prufer 序列的全部，所以不能写 $k-2$：

$$
\frac{\left[\sum_{i=1}^k(D_i-1)\right]!}{\prod_{i=1}^k(D_i-1)!}
$$

同样，由于这不是全部，所以这 $k$ 个点在 Prufer 序列中的位置是不固定的。由 Prufer 序列的性质，第 $k$ 个点出现 $(D_k-1)$ 次，所以还要乘上 $\binom{n-2}{\sum_{i=1}^k(D_i-1)}$。至于剩下的 $(n-k)$ 个无度点，我们把它填充到 Prufer 序列中剩下的 $\left[n-2-\sum_{i=1}^k(D_i-1)\right]$ 个空中。**由于这 $\boldsymbol{(n-k)}$ 个点的度数不固定，所以怎么填都是可以的，不用考虑排列的情况**。答案再乘上 $(n-k)^{n-2-\sum_{i=1}^k(D_i-1)}$ 得：

$$
\frac{\left[\sum_{i=1}^k(D_i-1)\right]!}{\prod_{i=1}^k(D_i-1)!}\times\binom{n-2}{\sum_{i=1}^k(D_i-1)}\times(n-k)^{n-2-\sum_{i=1}^k(D_i-1)}
$$

化简得：

$$
\frac{\left[\prod_{t=n-1-\sum_{i=1}^k(D_i-1)}^{n-2}t\right](n-k)^{n-2-\sum_{i=1}^k(D_i-1)}}{\prod_{i=1}^k(D_i-1)!}
$$

太繁琐了，我们令 $\sum_{i=1}^k(D_i-1)=s$，一下就将式子化简了：

$$
\frac{\left[\prod_{t=n-1-s}^{n-2}t\right](n-k)^{n-2-s}}{\prod_{i=1}^k(D_i-1)!}
$$

最后就是普通的分解质因数了。

### 坑点

- 注意统计答案要开高精。
- 高精数组开越大越好。

### 实现

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int MAXN = 1e5 + 5;
int n, d[MAXN], k, s;
int pw[MAXN], pm[MAXN];
vector<int> pri;
int ans[MAXN] = {1};

void init() {
    for (int i = 2; i < MAXN; i++) {
        if (!pm[i]) {
            pm[i] = i;
            pri.push_back(i);
        }
        for (auto j : pri) {
            if (i * j >= MAXN) break;
            pm[i * j] = j;
        }
    }
}

void mul(int b) {
    int tmp = 0;
    for (int i = 0; i < MAXN - 1; i++) {
        ans[i] = ans[i] * b + tmp;
        tmp = 0;
        if (ans[i] >= 10) {
            tmp = ans[i] / 10;
            ans[i] %= 10;
        }
    }
}

void print() {
    int len = MAXN - 1;
    while (!ans[len]) len--;
    for (int i = len; i >= 0; i--) cout << ans[i];
    cout << '\n';
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    init();
    cin >> n;
    for (int i = 1, x; i <= n; i++) {
        cin >> x;
        if (x == -1) continue;
        d[++k] = x;
        s += x - 1;
    } 
    for (int i = n - 1 - s; i <= n - 2; i++) {
        int x = i;
        while (x > 1) pw[pm[x]]++, x /= pm[x];
    }
    for (int i = 1; i <= n - 2 - s; i++) {
        int x = n - k;
        while (x > 1) pw[pm[x]]++, x /= pm[x];
    }
    for (int i = 1; i <= k; i++)
        for (int j = 1; j < d[i]; j++) {
            int x = j;
            while (x > 1) pw[pm[x]]--, x /= pm[x];
        }
    for (int i = 2; i < MAXN; i++) while (pw[i]--) mul(i);
    print();

    return 0;
}
```

不妨假设 $C_i$ 表示第 $i$ 个烧饼出炉的时间。

我们需要最小化 $\sum\limits_i (C_i - t_i) = \sum\limits_i C_i - \sum\limits_i t_i$，显然 $\sum\limits_i t_i$ 是固定的，只需要最小化 $\sum\limits_i C_i$。

于是我们可以得到一个很自然的贪心策略：把所有 $t_i$ 从小到大排序，每次就是能做尽量早做。

在这个贪心策略下，做烧饼的时间会被分成若干个连续段，如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/pytiq4jq.png)

（图是手绘的，不好看请见谅 qwq）

对于一个连续段（假设是 $[l, r]$），烧饼会从 $t_l$ 开始依次出炉。对于区间内的烧饼 $k$，显然有：

$$
C_k = (k - l + 1) \times d + t_l
$$

这是一个关于 $d$ 的一次函数！

因此，我们尝试写出某一段的贡献函数：

$$
f_{[l, r]}(d) = \sum\limits_{k = l}^r((k - l + 1) \times d + t_l)
$$

进行一些转化：

$$
f_{[l, r]}(d) = d \times \sum\limits_{k = l}^r (k - l + 1) + \sum\limits_{k = l}^r t_l
$$

$$
f_{[l, r]}(d) = d \times (\sum\limits_{k = l}^r k - \sum\limits_{k = l}^r l + \sum\limits_{k = l}^r 1) + \sum\limits_{k = l}^r t_l
$$

$$
f_{[l, r]}(d) = d \times (\frac{(l + r) \times (r - l + 1)}{2} - l \times (r - l + 1) + (r - l + 1)) + \sum\limits_{k = l}^r t_l
$$

$$
f_{[l, r]}(d) = d \times \frac{(r - l + 1) \times (r - l + 2)}{2} + (r - l + 1) \times t_l
$$

因此，对于询问时的每个 $d_i$，我们求出每个段 $\frac{(r - l + 1) \times (r - l + 2)}{2}$ 的和与 $(r - l + 1) \times t_l$ 的和即可。

我们不妨将 $d_i$ 从小到大排序，并按顺序处理询问。

当 $d$ 逐渐变大时，手玩一下刚才的图，会发现只可能出现每一段逐渐变长最终合并，不会分裂。

因此，容易想到用优先队列维护连续段之间最小 $d$ 是多少会发生合并。

另外，可以使用并查集处理段之间的合并。

实现的时候，可以通过新增一个 $0$ 时刻的顾客，处理必须从 $0$ 时刻开始做烧饼的问题。

综上，我们做到了总时间复杂度 $\mathcal{O}(n \log n)$。

参考代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
bool ST;
inline int read(){
    int x = 0, f = 1;
    char ch = getchar();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = getchar();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
inline void write(int x){
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) write(x / 10);
    putchar(x % 10 + '0');
    return;
}
int n, m, t[1000005], ans[1000005], xielv, jieju;
struct Node{
    int u, v;
    double d; // 阈值
    bool operator < (Node t) const{
        return d > t.d;
    }
}; priority_queue<Node> q;
struct DSU{
    int fa[1000005], sz[1000005], l[1000005], r[1000005];
    inline void init(){
        for(int i = 1; i <= n; i++){
            fa[i] = i;
            sz[i] = 1;
            l[i] = r[i] = i;
        }
        return;
    }
    inline int find(int k){
        if(fa[k] == k) return k;
        return fa[k] = find(fa[k]);
    }
    inline void merge(int u, int v){
        u = find(u), v = find(v);
        if(u == v) return;
        // 删去旧的贡献
        xielv -= (sz[u] * (sz[u] - 1) / 2) + (sz[v] * (sz[v] - 1) / 2);
        jieju -= sz[u] * t[l[u]] + sz[v] * t[l[v]];
        // 更新并查集
        fa[v] = u;
        sz[u] = sz[u] + sz[v];
        l[u] = min(l[u], l[v]), r[u] = max(r[u], r[v]);
        // 增加新的贡献
        xielv += sz[u] * (sz[u] - 1) / 2;
        jieju += sz[u] * t[l[u]];
        // 产生新的间距
        if(r[u] < n){
            q.push({u, r[u] + 1, 1.0 * (t[r[u] + 1] - t[u]) / sz[u]});
        }
        return;
    }
}dsu;
bool ED;
signed main(){
    n = read(), m = read();
    int sumt = 0;
    for(int i = 1; i <= n; i++) sumt += t[i] = read();
    t[++n] = 0; // 必须从 0 时刻开始
    sort(t + 1, t + 1 + n);
    dsu.init();
    for(int i = 1; i < n; i++) q.push({i, i + 1, 1.0 * (t[i + 1] - t[i])});
    xielv = 0, jieju = sumt;
    for(int d = 1; d <= 1000000; d++){ // 按升序处理每个 d
        while(!q.empty() && q.top().d <= d){
            auto t = q.top(); q.pop();
            dsu.merge(t.u, t.v);
        }
        ans[d] = (xielv * d + jieju) - sumt;
    }
    while(m--) write(ans[read()]), putchar('\n');
    cerr << 1.0 * abs(&ED - &ST) / 1024 / 1024 << " MB" << '\n';
    return 0;
}
```

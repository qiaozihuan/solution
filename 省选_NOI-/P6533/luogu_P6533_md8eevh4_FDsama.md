# [P6533 RELATIVNOST 题解](https://www.luogu.com.cn/problem/P6533)  
### 前情提要
本人在最近的模拟赛中遇到了一道这道题的加强版。  
然而题解区都是时间复杂度 $\mathcal O(nc^2+qc^2\log n)$ 的线段树上泛化物品合并的解法，无法通过加强版。  
这里提供两种更好的时空复杂度的解法。  
注意：第二种解法因为模数原因不能通过本题，但是有 $\mathcal O((n+q)c+q\log \text{Mod})$ 的理论最优复杂度。

### 题目简述
>给定 $n$ 个物品，若选择这个物品有 $a_i$ 种方案，不选择这个物品有 $b_i$ 种方案。  
>给你 $q$ 次修改，每次修改形如 $(i,a,b)$，指把 $a_i$ 改为 $a$，$b_i$ 改为 $b$。  
>对于每次修改结束后，统计至少选 $c$ 个物品的方案数（对 $\text{Mod}$ 取模）。   
>注意：修改之间**不是独立**的。  
>    
>原题数据范围：$1\le n,q \le 10^5，1\le c \le 20，1 \le a_i,b_i\le 10^9，\text{Mod}=10^4+7$。  
>本题加强版数据范围：$1\le n,q \le 10^6，1\le c \le 50，1 \le a_i,b_i\le 10^8，\text{Mod}=10^9+7$。

### 推导
首先来做一下两个方法共同的推导：  
先考虑无修改的**静态问题**：  
发现可以用一种类似于**背包**的 DP 解决。  
这里设 $dp_{i,j}$ 表示考虑到前 $i$ 个物品，选择了 $j$ 个物品的方案数。  
转移式显然为：$dp_{i,j}=dp_{i-1,j-1}\times a_i+dp_{i-1,j}\times b_i$。  
特别地，有：$dp_{i,0}=dp_{i-1,0}\times b_i$。  
初始值为：$dp_{0,0}=1$。

考虑怎样优化时间和空间。  
首先可以用滚动数组压掉一维。  
由于 $c$ 是固定的，考虑**正难则反**，用总方案数减去不合法方案数。  
显然，总方案数为 $\prod (a_i+b_i)$。    
那么答案就是：$\prod (a_i+b_i)-\sum\limits_{j=0}^{c-1}f_j$。  
注意：这里我们记 $f_j=dp_{n,j}$，发现只需要计算并保留 $0$ 到 $c-1$ 位即可。  
那么这里我们就能做到 $\mathcal O(nc)$ 地解决静态问题。

这里我们可以注意到：  
**合并物品的顺序并不会影响到最终的答案**。  
于是我们就能想到动态问题的做法。  

### 法一：线段树分治
（这里默认大家已经会线段树分治，不再赘述，不了解地可自行搜索）。 

修改可以离线，能解决静态问题，合并顺序不影响结果，于是我们考虑线段树分治。  
我们离线出每个物品 $(a,b)$ 的存在时间范围，在线段树上分为至多 $\mathcal O(\log q)$ 个区间，把这个物品插入这些区间。  
顺序遍历线段树，把这个物品合并到当前答案中即可。  
由于每个物品至多被合并 $\mathcal O(\log q)$ 次，而单次合并的复杂是 $\mathcal O(c)$ 的。  
且我们每次只保存遍历的链上的答案（实现的时候写了一个结构体），答案所占用的空间是 $\mathcal O(c\log q)$ 的。  
所以总的时间复杂度为 $\mathcal O((n+q)c\log q)$，空间复杂度为 $\mathcal O((n+q+c)\log q)$。

代码轻松跑到了 rk1：
```c++
#include <bits/stdc++.h>
using namespace std;

class FD {
private:
    inline static int Read() {
        int r = 0, f = 0, c = getchar();
        while((c < '0' || c > '9') && ~c) f |= c == '-', c = getchar();
        while(c >= '0' && c <= '9') r = (r << 1) + (r << 3) + (c ^ 48), c = getchar();
        return f ? -r : r;
    }

    typedef long long ll;
    static constexpr int AwA = 1e5 + 10;
    static constexpr int QwQ = 21;
    static constexpr int Mod = 1e4 + 7;

    struct Ans {
        ll tot;
        ll f[QwQ];
        Ans(int m) {
            tot = 1;
            memset(f, 0, sizeof(ll) * m);
            f[0] = 1;
        }
        inline void Update(pair<int, int> k, int m) {
            vector<ll> tmp(m);
            for(int i = m - 1; i; i--) tmp[i] = (f[i] * k.second + f[i - 1] * k.first) % Mod;
            tmp[0] = f[0] * k.second % Mod;
            for(int i = 0; i < m; i++) f[i] = tmp[i];
            tot = tot * (k.first + k.second) % Mod;
        }
    };

    int n, m, Q;
    pair<int, int> p[AwA << 1];
    vector<int> sgtr[AwA << 2];
    int lst[AwA], cur[AwA];
    ll ans[AwA];

    void Cover(int u, int l, int r, int lx, int rx, int v) {
        if(lx <= l && r <= rx) return sgtr[u].push_back(v);
        int mid = (l + r) >> 1;
        if(lx <= mid) Cover(u << 1, l, mid, lx, rx, v);
        if(mid < rx) Cover(u << 1 | 1, mid + 1, r, lx, rx, v);
    }

    void Dfs(int u, int l, int r, Ans st) {
        for(auto k : sgtr[u]) st.Update(p[k], m);
        if(l == r) {
            ans[l] = st.tot;
            for(int i = 0; i < m; i++) ans[l] -= st.f[i];
            ans[l] = (ans[l] % Mod + Mod) % Mod;
            return;
        }
        int mid = (l + r) >> 1;
        Dfs(u << 1, l, mid, st);
        Dfs(u << 1 | 1, mid + 1, r, st);
    }
public:
    inline void Main() {
        n = Read(), m = Read();
        for(int i = 1; i <= n; i++) p[i].first = Read();
        for(int i = 1; i <= n; i++) p[i].second = Read();
        for(int i = 1; i <= n; i++) lst[i] = 1, cur[i] = i;
        Q = Read();
        for(int i = 1, x, a, b; i <= Q; i++) {
            x = Read(), a = Read(), b = Read();
            p[i + n] = { a, b };
            if(lst[x] < i) Cover(1, 1, Q, lst[x], i - 1, cur[x]);
            lst[x] = i, cur[x] = i + n;
        }
        for(int i = 1; i <= n; i++) Cover(1, 1, Q, lst[i], Q, cur[i]);

        Dfs(1, 1, Q, Ans(m));
        for(int i = 1; i <= Q; i++) printf("%lld\n", ans[i]);
    }
} Fd;

int main() {
    Fd.Main();
    return 0;
}
```

### 法二：可逆背包
修改一个物品可看作先删除这个物品，再插入一个新的物品。  
由于物品合并顺序不影响结果，我们可以考虑可逆背包。

所谓的可逆背包，就是想办法使当前答案状态变为删去物品的答案状态。  
由于物品合并顺序不影响结果，我们可以把当前要删除的物品当作最后一个物品，那么我们考虑一个物品的贡献。

这里设当前答案数组为 $f_j$，删去该物品后答案数组为 $g_j$ ，则有：  
$f_j=g_{j-1}\times a+g_j\times b,f_0=g_0\times b$。  
则：  
$g_j=(f_j-g_{j-1}\times a)\times b^{-1},g_0=f_0 \times b^{-1}$。  
令总方案数为 $tot$，则有删去物品后总方案数为 $tot\times (a+b)^{-1}$。

那么只要能够求出逆元，我们就可以在 $\mathcal O(c)$ 的时间内删除该物品的贡献，然后再在同样的时间复杂度内插入新的物品。  
总时间复杂度为 $\mathcal O((n+q)c)$，空间复杂度为 $\mathcal O(n+c)$。

但是由于模数较小，不能计算逆元，所以无法通过本题。  
通过加强版的代码：
```c++
#include <bits/stdc++.h>
using namespace std;

class FD {
private:
    inline static int Read() {
        int r = 0, f = 0, c = getchar();
        while((c < '0' || c > '9') && ~c) f |= c == '-', c = getchar();
        while(c >= '0' && c <= '9') r = (r << 1) + (r << 3) + (c ^ 48), c = getchar();
        return f ? -r : r;
    }

    typedef long long ll;
    static constexpr int AwA = 1e6 + 10;
    static constexpr int QwQ = 51;
    static constexpr int Mod = 1e9 + 7;

    inline static ll Pow(ll a, ll b) {
        ll res = 1;
        while(b) {
            if(b & 1) res = res * a % Mod;
            a = a * a % Mod;
            b >>= 1;
        }
        return res;
    }

    int n, m, Q;
    int a[AwA], b[AwA];
    ll f[QwQ], g[QwQ], tot = 1;
public:
    inline void Main() {
        n = Read(), m = Read();
        for(int i = 1; i <= n; i++) a[i] = Read();
        for(int i = 1; i <= n; i++) b[i] = Read();

        f[0] = 1;
        for(int i = 1, j; i <= n; i++) {
            tot = (tot * (a[i] + b[i])) % Mod;
            memcpy(g, f, sizeof(ll) * m);
            f[0] = g[0] * b[i] % Mod;
            for(j = 1; j < m; j++) f[j] = (g[j - 1] * a[i] + g[j] * b[i]) % Mod;
        }

        Q = Read();
        for(int i = 1, x, j; i <= Q; i++) {
            x = Read();
            ll ib = Pow(b[x], Mod - 2);
            tot = tot * Pow(a[x] + b[x], Mod - 2) % Mod;
            g[0] = f[0] * ib % Mod;
            for(j = 1; j < m; j++) g[j] = (((f[j] - g[j - 1] * a[x]) % Mod + Mod) * ib) % Mod;

            a[x] = Read() % Mod, b[x] = Read() % Mod;
            tot = tot * (a[x] + b[x]) % Mod;
            f[0] = g[0] * b[x] % Mod;
            for(j = 1; j < m; j++) f[j] = (g[j - 1] * a[x] + g[j] * b[x]) % Mod;

            ll ans = tot;
            for(int j = 0; j < m; j++) ans = (ans - f[j] + Mod) % Mod;
            printf("%lld\n", ans);
        }
    }
} Fd;

int main() {
    Fd.Main();
    return 0;
}
```

## 思路
考虑如果没有让 $G$ 联通的条件，使 $f(p)$ 取最大值的 $p$ 如何构造：

记变量 $t=1$，

1. 倒序枚举 $i$，若 $a_i\ge 0$，则让 $p_i=t$，$t+1\to t$；
2. 顺序枚举 $i$，若 $a_i< 0$，则让 $p_i=t$，$t+1\to t$。

简单来说就是让所有 $a_i\ge 0$ 的计算次数达到上界，让所有 $a_i<0$ 的计算次数为 $0$。显然此时 $f(p)$ 达到上界。  

考虑此时的联通情况：记 $r=\max_{a_i\ge 0}i$，由上面可得 $p_r=1$ 且 $\max_{i=1}^rp_i<p_{r+1}<p_{r+2}<\dots<p_n$，由此可知 $[1,r]$ 中的点全部联通，$(r,n]$ 中每个点都单独为一个连通块。考虑调整。

---
记 $c_i=\sum_{j<i}[p_j>p_i]$，我们要最大化 $\sum_{i=r+1}^n c_i\times a_i$。  

将此时已经联通的 $[1,r]$ 看作一个点，我们要让 $[1,n]$ 中所有点联通后为一棵树。该构造下 $\sum_{i=r+1}^n c_i$ 最小，$\sum_{i=r+1}^n c_i\times a_i$ 才有可能最大。

一个显然的构造是初始让所有的 $c_i=0$，然后找到 $(r,n]$ 的最大值 $a_{x_1}$，使 $c_{x_1}=x_1-r$；再找到 $(x_1,n]$ 的最大值 $a_{x_2}$，使 $c_{x_2}=x_2-x_1$；……最后找到 $(x_{k-1},n]$ 的最大值 $a_{x_k}(x_k=n)$，使 $c_{x_k}=x_k-x_{k-1}$。此时 $\sum_{i=r+1}^n c_i\times a_i$ 显然达到上界。  

只需要考虑如何构造其所对应的 $p$ 且能够联通。我想到了一个绝妙的方法，不过这里写不下了。详见代码。  

已经知道了 $p$，使用树状数组求出 $f(p)$ 即可。
## 代码
```cpp lines=59-62
#include <bits/stdc++.h>
using namespace std;
#define endl "\n"
#define LL long long
template <typename T> void chmax(T &x, T y) { if(y > x) x = y; }
template <typename T> void chmin(T &x, T y) { if(y < x) x = y; }
#define fer(i, a, b, args...) for(int i = (a), ##args; i <= (b); i ++)
#define fel(i, a, b, args...) for(int i = (a), ##args; i >= (b); i --)
const int N = 2e5 + 10;
#define fi first
#define se second
int T, n; 
int lowbit(int x) { return x & -x; }
int s[N]; 
void add(int x, int v) {
    for(; x <= n; x += lowbit(x))
        s[x] += v; 
}
int query(int x) {
    int ans = 0; 
    for(; x; x -= lowbit(x))
        ans += s[x]; 
    return ans; 
}
int a[N], p[N]; 
pair <int, int> hzmx[N]; 
signed main() { 
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr); 
    cin >> T; 
    while(T --) {
        cin >> n; 
        vector <int> c[2]; 
        fer(i, 1, n) {
            cin >> a[i]; 
            c[a[i] < 0].push_back(i); 
            s[i] = 0; 
        }
        hzmx[n + 1] = {-1e9, 0}; 
        fel(i, n, 1) hzmx[i] = max(hzmx[i + 1], make_pair(a[i], i)); 
        int t = 0, l = 1; 
        reverse(c[0].begin(), c[0].end());
//不考虑 G 联通构造 p
        for(auto &x : c[0]) p[x] = ++ t;
        for(auto &x : c[1]) p[x] = ++ t;
//此基础上调整 p 使得 G 联通
        t = l = 1; 
        if(!c[0].empty()) {
            l = c[0][0] + 1; 
            fel(i, c[0][0], 1) {
                if(a[i] < 0) {
                    t = i; 
                    break; 
                }
            }
        }
        for(int r; l <= n; l = r + 1) {
            r = hzmx[l].se; //每次找到区间最小值
            fer(i, l, r - 1) swap(p[i], p[i + 1]); //让 r 向 [l,r) 中每个点连边，使 [l,r] 联通。
            if(l != t) //当且仅当 a 中全为负数时第一次循环成立，此时不需要再向前面连边。
                swap(p[r], p[t]); //让 r 向 t 连边，使 [1,r] 联通，且保证 [l,r) 不存在某个点向 t 连边。
            if(r > l) t = r - 1; //找到一个合适的 t 满足上述条件。
        }
//求 f(p)
        LL ans = 0; 
        fer(i, 1, n) {
            ans += 1ll * (query(n) - query(p[i])) * a[i]; 
            add(p[i], 1); 
        }
        cout << ans << endl; 
        fer(i, 1, n) cout << p[i] << " \n"[i == n]; 
    }
    return 0; 
}
```
当然可以 $O(n)$ 求出 $f(p)$，不过没什么必要。

~~不过我还是拿到了最优解。~~

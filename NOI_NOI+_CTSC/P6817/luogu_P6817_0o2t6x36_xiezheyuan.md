## 简要题意

给定一个长度为 $n$ 的序列 $a$，你需要选出 $k$ 个数使得它们在模 $m$ 意义下相等。要求 $m\geq 2$。

求出以 $k$ 为第一关键字，$m$ 为第二关键字的 $k,m$ 最大值。

$2\leq n\leq 10^5,1\leq a_i\leq 10^7$。

## 思路

安利一篇别人写的博客 [贪心与随机化](https://www.cnblogs.com/SuporShoop/p/18514573)，感觉讲的很详细。

> 引理：存在一个 $k$ 使得 $k\geq\lceil\frac{n}{2}\rceil$。

取 $m=2$ 即可，根据鸽巢原理易证。

然后我们就得到一个推论：

> 对于任意一个 $a_i$，$a_i$ 位于选出的数内的概率大于 $\frac{1}{2}$。

考虑给出的这个结论有什么用。不妨随机选取一个 $a_i$，然后令 $b_j\leftarrow |a_i-a_j|$。那么相当于我们要选出 $j$ 个数，使得它们的 $\gcd$ 大于 $1$。

注意到枚举 $\gcd$ 是无法接受的，不过不妨记录 $\gcd$ 的质因子。具体地，我们可以将每个 $b_i$ 分解质因数，用一个 `map` 统计所有质因子出现次数即可。最后我们选出出现次数最多的质因子，将包含这些质因子的数取 $\gcd$ 即可。

至于分解质因数的方法，如果用筛法预处理会 MLE，如果暴力会 TLE。一种比较好的方法是预先处理出每一个数的任意一个质因子，这样就节省了枚举的时间。

单次正确率下界为 $\frac{1}{2}$，运行 $k$ 次可以得到 $1-(\frac{1}{2})^k=\frac{2^k-1}{2^k}$ 的正确率。

## 代码

**实现的时候注意随机的 $a_i$ 可能相同。**

实现用的是卡时，所以抢到了最劣解。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5, M = 1e7 + 5;
int n, a[N], b[N], pri[M], tot, f[M];
bool vis[M];
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());

void sieve(int n){
    for(int i=2;i<=n;i++){
        if(!vis[i]) pri[++tot] = i;
        for(int j=1;j<=tot&&1ll*i*pri[j]<=n;j++){
            vis[i * pri[j]] = 1;
            if(!(i % pri[j])) break;
        }
    }
    for(int i=1;i<=tot;i++){
        for(int j=pri[i];j<=n;j+=pri[i]) f[j] = pri[i];
    }
}

pair<int,int> solve(){
    int pos = rnd() % n + 1;
    map<int,int> mp;
    for(int i=1;i<=n;i++){
        b[i] = abs(a[i] - a[pos]);
        int c = b[i];
        while(c > 1){
            int d = f[c]; mp[d]++;
            while(!(c % d)) c /= d;
        }
    }
    int mx = 0, ans = 0;
    for(auto [x, y] : mp) mx = max(mx, y);
    for(auto [x, y] : mp){
        if(y == mx){
            int ret = 0;
            for(int i=1;i<=n;i++){
                if(!(b[i] % x)) ret = __gcd(ret, b[i]);
            }
            ans = max(ans, ret);
        }
    }
    return {mx + count(b + 1, b + n + 1, 0), ans};
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n;
    for(int i=1;i<=n;i++) cin >> a[i];
    sieve(*max_element(a + 1, a + n + 1));
    pair<int,int> res(0, 0);
    while((double)clock() / CLOCKS_PER_SEC < 1.75) res = max(res, solve());
    cout << res.first << ' ' << res.second << '\n';
    return 0;
}

// Written by xiezheyuan
```

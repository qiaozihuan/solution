> - 构造一个序列 $a$ 满足所有子区间 $\text{mex}$ 的和等于 $c$。
> - $0 \le c \le 2\cdot 10^9$，你需要保证构造的序列长度 $n \le 3000$。

首先拆 $\text{mex}$ 的贡献，$\sum \text{mex} = \sum d_i$，其中 $d_i$ 表示同时包含 $0,1,\ldots,i$ 的子区间数量。

注意到 $c$ 大概是 $\mathcal O(n^3)$ 级别的，有一种很自然的构造是 $[\inf,\inf,\ldots,\inf,0,1,2,\ldots,x]$，不妨记 $0$ 的位置是 $i$，贡献是 $f_i = i \cdot \sum \limits_{j=1}^{n-i+1}j = \dfrac{i(n-i+2)(n-i+1)}{2}$。我们把 $f_i$ 叫做 $i$ 位置的上界。

考虑一个 $0$ 开头的序列，我们钦定后面的数字除了 $\inf$ 外互不相同。每个位置我们选择填 $\inf$ 或者上一个非 $\inf$ 数加 $1$，前者没有贡献，后者贡献 $n-i+1$。那么不难发现，$\forall x \in [1,\dfrac{n(n+1)}{2}]$ 的数字都可以通过数字和 $\inf$ 的组合凑出来，构造是一个经典的贪心：能减就减。

如果 $c$ 存在一个因数 $x$ 满足 $f_x \ge c$，那么直接在 $x$ 位置填 $0$，然后后面去按照上面构造一个 $\dfrac{c}{x}$。否则，不难想到将 $c$ 拆成 $y+b$，使得 $y$ 满足上面 $c$ 的性质，然后在 $b$ 位置放上后面填的最大非 $\inf$ 值 $+1$。

举个例子，考虑下面的构造：$c = 33$，我们令 $y = 32,b = 1$，构造 $[3,\inf,\inf,0,1,\inf,2]$，其中 $0 \sim 2$ 贡献了 $4 \times (4+3+1)=32$，而最后的 $3$ 填在 $b$ 位置。

但是上面的构造其实存在一些小问题：

- $y$ 的因子 $x$ 必须满足 $x > b$，否则最后一步填 $b$ 无法造成贡献。
- 如果序列末尾填的是 $\inf$，那么填 $b$ 位置造成的贡献其实乘上了一个系数（$n$ 减去序列最后一个非 $\inf$ 数字的位置）。解决办法是我们钦定序列末尾一定不填 $\inf$，这就要求 $\dfrac{c}{x} \ne 2$。然而 $c$ 比较小时实际上不一定存在合法的 $x$，请特判。

~~感觉写的好抽象啊，要是没看懂还是看看代码吧（~~

```cpp
/**
 *    author: sunkuangzheng
 *    created: 05.10.2024 15:17:34
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
using namespace std;
mt19937 rd(time(0));
namespace A{ // c 比较小的时候的特判
    int T,n,posl,c,posr;
    int fp(int x,int k){
        for(int i = max(k + 1,posl);i <= posr;i ++)
            if(x % i == 0) return i;
        return -1;
    }void los(int c){
        if(!c) return cout << "1\n1\n",void();
        if(c == 1) return cout << "1\n0\n",void();
        posl = -1,posr = -1;
        for(int i = 1;i <= 3000;i ++){
            if(1ll * i * (3000 - i + 1) * (3000 - i + 2) / 2 >= c) {posl = i; break;}
        }for(int i = 3000;i >= 1;i --){
            if(1ll * i * (3000 - i + 1) * (3000 - i + 2) / 2 >= c) {posr = i; break;}
        }
        if(posl == -1) return cout << "-1\n",void();
        for(int i = c;i >= c - 2700;i --){
            if(fp(i,c - i) != -1){
                int s = fp(i,c - i),sm = i / s;
                // debug(sm);
                vector<int> t;
                for(int j = 3000 - s + 1;j >= 1;j --) if(sm >= j) t.push_back(j),sm -= j;
                if(sm > 0) continue;
                assert(sm == 0);
                // debug(sm);
                n = s + t.front() - 1;
                assert(n <= 3000);
                vector<int> as(n + 1,1e9);
                as[s] = 0;
                for(int j = 1;j < t.size();j ++)
                    as[n - t[j] + 1] = j;
                as[c - i] = t.size();
                cout << n << "\n";
                for(int j = 1;j <= n;j ++) cout << as[j] << " ";
                cout << "\n";
                // {
                //     //check
                //     ll smx = 0;
                //     for(int j = 1;j <= n;j ++){
                //         vector<int> vis(n + 5,0); int mex = 0;
                //         for(int k = j;k <= n;k ++){
                //             if(as[k] <= n + 1){
                //                 vis[as[k]] = 1;
                //                 while(vis[mex]) mex ++;
                //             } smx += mex;
                //         }
                //     }assert(smx >= c);
                //     // cerr << smx << "\n";
                // }
                return ;
            }
        }assert(0);
    }
}
int T,n,posl,c,posr;
int fp(int x,int k){
    for(int i = k + 1;i <= min(3000,(x - 1) / 2);i ++)
        if(1ll * i * (3000 - i + 1) * (3000 - i + 2) / 2 >= c && x % i == 0) return i;
    return -1;
}void los(){
    cin >> c;
    if(c <= 4000) return A::los(c);
    // c = rd() % 8000000 + 1;
    if(!c) return cout << "1\n1\n",void();
    if(c == 1) return cout << "1\n0\n",void();
    // cerr << c << " ";
    for(int i = c;i >= c - 2700;i --){
        if(fp(i,c - i) != -1){
            int s = fp(i,c - i),sm = i / s;
            // debug(sm);
            vector<int> t;
            sm --;
            for(int j = 3000 - s + 1;j >= 2;j --) if(sm - j >= 2 || sm - j == 0) 
                t.push_back(j),sm -= j;
            if(sm > 0) continue;
            assert(sm == 0);
            t.push_back(1);
            // debug(sm);
            n = s + t.front() - 1;
            assert(n <= 3000);
            vector<int> as(n + 1,1e9);
            as[s] = 0;
            for(int j = 1;j < t.size();j ++)
                as[n - t[j] + 1] = j;
            as[c - i] = t.size();
            cout << n << "\n";
            for(int j = 1;j <= n;j ++) cout << as[j] << " ";
            cout << "\n";
            // {
            //     //check
            //     ll smx = 0;
            //     for(int j = 1;j <= n;j ++){
            //         vector<int> vis(n + 5,0); int mex = 0;
            //         for(int k = j;k <= n;k ++){
            //             if(as[k] <= n + 1){
            //                 vis[as[k]] = 1;
            //                 while(vis[mex]) mex ++;
            //             } smx += mex;
            //         }
            //     }cerr << smx << "\n";
            //     assert(smx == c);
                
            // }
            return ;
        }
    }assert(0);
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    for(cin >> T;T --;) los();
}
```

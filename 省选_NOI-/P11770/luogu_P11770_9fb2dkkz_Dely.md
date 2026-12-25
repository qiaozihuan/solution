不得不说这一次洛谷月赛用心了，~~第一题就把我这样的蒟蒻打爆了。~~

# Solution 1

妈妈我会暴力！

时间复杂度 $O(Tn \log n)$，期望得分 $15 pts$。

# Solution 2

对于这道题，我们可以探索一下性质，这里我们以 $n=10$ 为例。

![](https://cdn.luogu.com.cn/upload/image_hosting/qwwwsbut.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/jd6gho47.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/58dxdl3c.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/d8cfp1n8.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/tjsos29l.png)

如图所示，对于编号为 $i$ 的窗沿，它最大的一坨积雪肯定是由它编号除以它编号的最大质因数转移的。

感性理解一下，首先考虑质数，在 $1$ 号的雪吹完之后，更小的质因数意味着基础数值 $V$ 更大，在相同的 $n$ 内可以吹到的窗沿更多，积雪也就越大。

然后，被这些质数吹到的合数肯定能获得较大 $V$ 的雪球，又可以贡献给它编号的倍数对应的窗沿。

由此对于编号为 $i$ 的窗沿，它的最大雪球应该是编号为 $\frac{i}{max_{p_i}}$ 的窗沿的最大雪球的 $V$ 加上 $1-max_{p_i}+\frac{n}{\frac{i}{max_{p_i}}}$，用欧拉筛把每一个数的最大质因数和最小质因数预处理，就可以去掉一只 $\log$，荣获 $50 pts$。

# Solution 3

我们发现这道题的性质已经挖掘得差不多了，那么有什么代码能够再优化一下时间复杂度呢？

有的，兄弟，有的。

因为我们答案只关注在一个 $n$ 下所有窗沿的最大 $V$ 雪球的体积和，而非在一个 $n$ 下单个窗沿的最大 $V$ 雪球的体积。

所以我们可以考虑注意到一个可以预处理出所有 $n$ 下所有窗沿的最大 $V$ 雪球的体积和。

此时我们可以想如何推出新增一个窗沿对答案造成的贡献，只要推出来这个做一次前缀和答案就出来了。

然后我们可以反向思考，从 $\frac{i}{max_{p_i}}$ 去推它给 $i$ 的贡献，即对于一个 $i$，它贡献的 $1−max_{p_i}$ 在 $i×j$ 中被统计到当且仅当 $i×j$ 能除掉几个最大质因数变成 $i$，翻译成人话就是 $j$ 的最小质因数不小于 $i$ 的最大质因数。

这样时间复杂度为 $O(n \log n + T)$，就不会炸了。

# Code

结合代码理解一下。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define f(n,m,i) for (register long long i(n);i <= m;++ i)
#define fc(n,m,i) for (register long long i(n);i >= m;-- i)
#define dbug(x) cerr<<(#x)<<':'<<x<<' ';
#define ent cerr<<'\n';
#define max(a,b) (((a)>(b))?(a):(b))
inline void C(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0),cerr.tie(0);
}
bool inp[2000005];//不是质数的
long long prime[2000005];//质数
long long cnt,t(-1),n,ans[2000005];//顾名思义
long long maxp[2000005],minp[2000005];//最大&最小质因数
inline void pre(){//预处理
    maxp[1] = minp[1] = 1;
    f(2,2000000,i){
        if(!inp[i]){
            prime[++ cnt] = maxp[i] = minp[i] = i;
        }//质数的最大质因数和最小质因数都是自身
        f(1,cnt,j){
            long long c(prime[j] * i);
            if (c > 2000000){
                break;
            }
            inp[c] = true;//显然
            maxp[c] = maxp[i];//修改最大质因数
            minp[c] = prime[j];//修改最小质因数
            if(!(i % prime[j])){
                break;
            }
        }
    }
    f(2,2000000,i){
        ans[i] += 1 - maxp[i];
        long long man(2000000 / i);
        f(2,man,j){
            if(minp[j] >= maxp[i]){//j的最小质因数不小于i的最大质因数
                ans[i * j] += 1 - maxp[i];
            }
        }//从ans[i/maxpi]转移到ans[i]并预先加上1 - maxpi
    }
    f(1,2000000,i){
        long long tot(0),man(2000000 / i);
        f(2,man,j){
            ans[i * j] += tot;
            if(minp[j] >= maxp[i]){
                ans[i * j] += j;
                ++ tot;
            }
        }//考虑n/i/maxpi
    }
    f(2,2000000,i){
        ans[i] += ans[i - 1];
    }//前缀和
    return;
}
int main(){
    Genshin_Impact:
    if (t == -1){
        C(),pre();
        cin >> t;
    }
    if (!t){
        dbug(clock())
        return 0;
    }
    long long n;
    cin >> n;
    cout << ans[n] + n << endl;//最后加上个n，就是来自第一个窗沿的V的转移
    -- t;
    goto Genshin_Impact;
}
/*
g++ t1.cpp -o code
./code

5
1
5
3
114514
2000000

*/
```

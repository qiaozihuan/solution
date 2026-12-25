[P3532 [POI 2012] ODL-Distance](https://www.luogu.com.cn/problem/P3532)

感觉本质水紫。

## 题意

定义 $x,y$ 之间的距离 $d(x,y)$ 为 $x$ 最少通过乘/除 $d(x,y)$ 个质数得到 $y$。

给定 $n$ 个数，$a_1,a_2,a_3\cdots a_n$，对于每个 $i\in[1,n]$，求 $j\in[1,n],j\ne i$ 满足 $d(a_i,a_j)$ 最小，如果有多个 $j$ 满足要求，输出最小的。

## 思路

稍微观察一下，记 $x$ 的质因数分解是 $x=\prod p_{x,j}^{k_{x,j}}$，$y$ 的质因数分解是 $y=\prod p_{y,j}^{k_{y,j}}$，那么有 $d(x,y)=\sum|k_{x,j}-k_{y,j}|$。

简化一下，记 $cnt_i$ 为 $i$ 的**可重**质因数个数，即质因数分解里的指数和。

然后有 $d(i,j)=cnt_{\frac{i}{\gcd(i,j)}}+cnt_{\frac{j}{\gcd(i,j)}}$。

这个 $cnt$ 显然可以线性筛在 $O(V)$ 时间内预处理出来的，其中 $V$ 是值域。

那么到这枚举 $j$ 的话可以在 $O(n^2\log n)$ 的时间复杂度内解决，期望得分 30pts。

考虑进一步化简，有 $d(i,j)=cnt_i+cnt_j-2\times cnt_{\gcd(i,j)}$。

那现在就是要最小化 $cnt_j-2\times cnt_{\gcd(i,j)}$ 这个东西。考虑这东西怎么做。

一个很经典的 Trick 是利用 $O(\sqrt V)$ 的枚举因数代替 $O(n)$ 的枚举 $j$。枚举 $i$ 的因数 $d$，钦定 $d$ 是 $\gcd(i,j)$，找到满足 $d\mid j$ 的 $j$。

容易证明，对于 $\forall d>\gcd(i,j)$，一定有 $d\mid i,d\mid j$ 不同时成立；$\forall d\le\gcd(i,j)$，这样找到的 $d(i,j)$ 一定大于等于最小值，也就是答案。

那么我们对于每个 $d$，预处理找到 $cnt_i$ 最小的满足 $d\mid i$ 的 $i$，记为 $res_d$。如果有多个满足要求的 $i$，保留最小那个。对于每个 $a_i$，枚举它的因数 $d$，根据 $res_d$ 更新答案即可。

这里还有一个问题：如果只预处理最小的那个 $res_d$，那么枚举 $a_i$ 的时候可能出现 $i=res_d$ 的情况。所以再多预处理一个次小的 $res_d$ 就行，如果 $i=res_d$，更新答案的时候再考虑次小的 $res_d$。

时间复杂度 $O(V+n\sqrt V)$。

## 实现

```cpp
#include<bits/stdc++.h>
#define N 100010
#define V 1000010
#define INF 0x3f3f3f3f
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
int n , a[N] , cnt[V] , prime[V] , tot;
int res1[V] , res2[V] , ans[N] , ma[N];
vector<int> fac[N];
inline void init(){
    for(int i = 2 ; i < V ; ++i){
        if(!cnt[i]){
            cnt[i] = 1;
            prime[++tot] = i;
        }
        for(int j = 1 ; j <= tot ; ++j){
            if(1LL * i * prime[j] >= V)
                break;
            cnt[i * prime[j]] = cnt[i] + 1;
            if(i % prime[j] == 0)
                break;
        }
    }
}
bool cmp(int x , int y){
    if(y == 0)
        return true;
    if(cnt[a[x]] != cnt[a[y]])
        return cnt[a[x]] < cnt[a[y]];
    return x < y;
}
inline void update(int i , int d){
    if(cmp(i , res1[d])){
        res2[d] = res1[d];
        res1[d] = i;
    }
    else if(cmp(i , res2[d]))
        res2[d] = i;
}
inline void solve(int i , int d){
    int j = (res1[d] == i) ? res2[d] : res1[d];
    if(j == 0)
        return;
    int num = cnt[a[i]] + cnt[a[j]] - 2 * cnt[d];
    if(num < ma[i] || (num == ma[i] && j < ans[i]))
        ans[i] = j , ma[i] = num;
}
int main(){
    //freopen(".in" , "r" , stdin);
    //freopen(".out" , "w" , stdout);
    init();
    scanf("%d" , &n);
    for(int i = 1 ; i <= n ; ++i)
        scanf("%d" , &a[i]);
    for(int i = 1 ; i <= n ; ++i){
        for(int d = 1 ; 1LL * d * d <= a[i] ; ++d){
            if(!(a[i] % d)){
                fac[i].push_back(d);
                update(i , d);
                if(d * d != a[i])
                    update(i , a[i] / d);
            }
        }
    }
    memset(ma , 0x3f , sizeof(ma));
    for(int i = 1 ; i <= n ; ++i){
        for(int d : fac[i]){
            solve(i , d);
            if(d * d != a[i])
                solve(i , a[i] / d);
        }
        printf("%d\n" , ans[i]);
    }
    return 0;
}
```

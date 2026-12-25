考虑比较好统计的是 $\sum ask(u,1)$，对于树根，被两个儿子统计了 $2$ 次，对于叶子，被一个父亲统计了 $1$ 次，此外所有点均被统计了 $3$ 次。

因此我们需要求出树根及叶子的值，对于树根，可以通过每个点 $ask(u,h)$，答案为 $0$ 即为树根，但是并不能求出树根的值，由此可以推广出每个点 $ask(u,h+1)$ 判断树根及其左右儿子，再对这三个点单独 $ask(u,h)$，其中左右儿子的答案恰好为另一棵子树叶子的值。

对于树根，可以对于树根 $rt$ 的两个儿子 $l,r$ 分别 $ask(u,1)$，减去 $ask(rt,2)$ 再除二即可，注意这里的 $ask(u,1)$ 在第一步已经求过了，不计入询问次数。

答案即为 $\sum_{u\in[1,n]} ask(u,1)+2(ask(l,h)+ask(r,h))+\frac{ask(l,1)+ask(r,1)-ask(rt,2)}{2}$，花费了 $2n+4$ 次询问，发现 $ask(u,h+1)$ 这一步只需要查询 $n-1$ 个点也能得出根及其左右儿子，优化到了 $2n+3$，其中查询次数最多点为树根 $4$ 次。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=40100;
ll a[N];
ll ask(int u, int d);
ll solve(int subtask,int h){
    ll n=(1ll<<h)-1;
    vector<int> b;
    b.clear();
    for (int i=1;i<n;i++){
        if (ask(i,h+1)==0) b.push_back(i);
    }
    if (b.size()<3) b.push_back(n);
    int rt=0;
    ll tmp=0,sum=0,sum2=0;
    if ((tmp=ask(b[0],h))==0) rt=0;
    else sum+=tmp*2;
    if ((tmp=ask(b[1],h))==0) rt=1;
    else sum+=tmp*2;
    if ((tmp=ask(b[2],h))==0) rt=2;
    else sum+=tmp*2;
    for (int i=1;i<=n;i++){
        ll x=ask(i,1);
        sum+=x;
        for (int j=0;j<3;j++){
            if (b[j]==i  and j!=rt) sum2+=x;
        }
    }
    sum2=(sum2-ask(b[rt],2))/2;
    return (sum+sum2)/3;
}
```
:::

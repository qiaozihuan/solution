什么传奇脑电波题。

首先第一次询问肯定只能问 $P_0-1$，然后会问出一个形如 $P_1+P_{l_1}+P_{l_2}+\dots+P_{l_k}=c$ 的信息，然后发现 $1$ 不能再选了，为了防止选 $1$ 考虑想办法把 $P_1$ 问出来，但是发现想直接问出来貌似很难。

于是退而求其次一下，找一个一定不会再选 $1$ 的方案问一下，发现 $\left\lfloor\frac{c}{k+1}\right\rfloor$ 就是一个一定不会再选 $1$ 但是至少会选一个的方案（因为 $\left\lfloor\frac{c}{k+1}\right\rfloor \geq P_{l_k}$），然后又会问出一堆东西，然后咋办？

镇定思考一下，发现想要构造出刚好让每个物品次数直接达标的方案很难，所以尝试在物品 $i$ 被选不超过 $i$ 次的前提下把 $P_i$ 问出来。然后再一个个地把次数叠满。

现在接着考虑怎么问出 $P_1$，当问了 $\left\lfloor\frac{c}{k+1}\right\rfloor$ 了之后，得到了 $P_{r_1}+P_{r_2}+\dots+P_{r_m}=z$ 的信息，其中 $r_1 > 1$。而我们希望把 $P_{l_1},\dots,P_{l_k}$ 全部问出来，这样就能推出 $P_1$ 了。

为了拆解问题，不妨假装我们已经构造出了一个非常厉害的策略，对于 $P_{r_1}+P_{r_2}+\dots+P_{r_m}=z$ 递归之后得到了所有 $j \geq r_1$ 的 $P_j$，由于 $1 < r_1 \leq l_k$（因为 $\left\lfloor\frac{c}{k+1}\right\rfloor \geq P_{l_k}$）所以会确定 $l_1,l_2,\dots,l_k$ 的一个非空后缀的 $P$ 值，于是你可以得到新的信息为：$P_1+P_{l_1}+\dots+P_{l_k'}=c'$，其中 $k'<k$，仿照上面的过程继续问下去，最后就可以确定 $P_1$ 的值。

把 $P_1$ 推广到 $P_L$，发现在前面假设的策略存在的前提下实现了一个对于 $L,R$ 在知道了所有 $j>R$ 的 $P_j$ 后可以问出所有 $L \leq i \leq R$ 的 $P_i$ 的策略，这个策略刚好是满足假设要求的，并且发现在询问过程中一个点 $i$ 最多在处理点 $j \in [1,i)$ 时被问到，而总次数不会超过 $\sum_{i=1}^{99} i = 5000$，那么这个题就做完了。

```cpp
#include<bits/stdc++.h>
#include "souvenirs.h"
using namespace std;
#define ll long long
const int maxn = 114;
ll cst[maxn];
int cnt[maxn];
int n;
void solve(int l,int r,ll tp,pair<vector<int>, long long> res){
    for(int x:res.first) cnt[x]++;
    ll y=tp-res.second;
    if(res.first.size()==1){
        cst[l]=y;
        if(l!=r) solve(l+1,r,cst[l]-1,transaction(cst[l]-1));
    }else{
        while(res.first.back()>r) y-=cst[res.first.back()],res.first.pop_back();
        int u=r;
        while(res.first.size()>1){
            ll ntp=y/res.first.size();
            pair<vector<int>, long long> nres=transaction(ntp);
            solve(nres.first[0],u,ntp,nres);
            u=nres.first[0]-1;
            while(res.first.back()>u) y-=cst[res.first.back()],res.first.pop_back();
        }
        cst[l]=y;
        if(l!=u) solve(l+1,u,cst[l]-1,transaction(cst[l]-1));
    }
}
void buy_souvenirs(int N, long long P0){
    n=N;
    solve(1,n-1,P0-1,transaction(P0-1));
    for(int i=1;i<n;i++){
        while(cnt[i]<i) transaction(cst[i]),cnt[i]++;
    }
}
```

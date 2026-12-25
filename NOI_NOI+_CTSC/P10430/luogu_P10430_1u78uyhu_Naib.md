#### [[JOISC 2024 Day1] 鱼 3](https://www.luogu.com.cn/problem/P10430)

> 给定一个序列 $A$ 和 $C$ 和一个常数 $D$。有 $q$ 组询问，每次给你 $l,r$，你需要做一下两种操作把 $A_{l,r}$ 变成 $C_{l,r}$：
>
> 1. 选择一个单点 $i$，$A_{i}\leftarrow A_{i}+D$。
> 2. 选择一个后缀 $i$，$\forall j\ge i,A_{j}\leftarrow A_{j}+1$。
>
> 求最小的 1 操作数。
>
> $n,q\le 2\times 10^5$。

支持在线询问的单 log 做法。

首先记 $B_{i}=C_{i}-A_{i}$，一次操作即单点 $-D$ 或者后缀 $-1$。因为 2 操作没有次数限制，所以考虑什么时候只用 2 操作就可以还原。不难发现合法即 $B_{i}$ 单调不降。

因为 $D$ 是常数，所以考虑把 $B_{i}$ 拆成 $K_{i}\times D+R_{i}$。假设最终变成了 $H_{i}\times D+R_{i}$，那么有 $H_{i}=\min(K_{i},H_{i+1}-(R_{i} > R_{i+1}))$。

注意到如果 $\min$ 取到了 $K_{i}$，那么 $i$ 以及之前的部分就与前面的 $H$ 无关了。所以对于每个 $i$，我们先预处理出当 $H_{i}=K_{i}$ 时，最大的 $j$ 满足 $H_{j}=K_{j}$，同时我们在处理出中间的 $H_{i}$ 的和。这是好统计的：直接暴力跳就行，假设已经求出了前面的 $j$ 对应的 $pos_{j}$。那么跳到 $j$ 的时候，必然有 $H_{i} < K_{i}$。所以我们可以直接跳到 $to_{i}$ 去，中间的贡献预处理前缀和后也是好算的。

然后考虑对于一个询问 $l,r$，那么就是从 $r$ 开始往前跳，直到跳出 $l$ 的前一步，那一段不完整的区间同样可以快速求解。

现在唯一的问题就是加速这个跳的过程，也非常简单，直接上 ST 表就好了。

复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const ll maxn=3e5+5;

ll c[maxn];
ll K[maxn], R[maxn], C[maxn], SC[maxn], SK[maxn];
ll H[maxn], to[maxn];
ll MC[20][maxn], lg[maxn];
ll F[20][maxn], G[20][maxn], P[20][maxn];

ll ask(ll l,ll r) {
    ll k=lg[r-l+1];
    return min(MC[k][l],MC[k][r-(1<<k)+1]);
}

int main() {
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    ll n,d; cin>>n>>d;
    for(ll i=1;i<=n;i++) {
        cin>>c[i];
        K[i]=c[i]/d;
        R[i]=c[i]%d;
        SK[i]=SK[i-1]+K[i];
    }
    for(ll i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
    for(ll i=n-1;i>=1;i--) C[i]=C[i+1]-(R[i]>R[i+1]), SC[i]=SC[i+1]+C[i];
    for(ll i=1;i<=n;i++) MC[0][i]=C[i];
    for(ll j=1;(1<<j)<=n;j++) {
        for(ll i=1;i+(1<<j)-1<=n;i++) {
            MC[j][i]=min(MC[j-1][i],MC[j-1][i+(1<<j-1)]);
        }
    }
    for(ll i=1;i<=n;i++) {
        to[i]=i-1;
        ll val=K[i]-(R[i-1]>R[i]);
        while(to[i]&&val<K[to[i]]) {
            val=val+C[to[to[i]]]-C[to[i]];
            to[i]=to[to[i]];
        }
        F[0][i]=to[i];
        G[0][i]=SC[to[i]+1]-SC[i+1]+(i-to[i])*(K[i]-C[i]);
        ll v=ask(to[i]+1,i)-C[i]+K[i];
        if(v<0) P[0][i]=1;
    }
    for(int j=1;(1<<j)<=n;j++) {
        for(int i=1;i<=n;i++) {
            F[j][i]=F[j-1][F[j-1][i]];
            G[j][i]=G[j-1][i]+G[j-1][F[j-1][i]];
            P[j][i]=P[j-1][i]|P[j-1][F[j-1][i]];
        }
    }
    ll q; cin>>q;
    while(q--) {
        ll l,r; cin>>l>>r;
        H[r]=K[r];
        ll flag=0, sum=0;
        ll p=r;
        sum=SK[r]-SK[l-1];
        for(int i=19;i>=0;i--) if(F[i][p]>=l) {
            sum-= G[i][p];
            flag|=P[i][p];
            p=F[i][p];
        }
        sum-= SC[l]-SC[p+1]+(p-l+1)*(K[p]-C[p]);
        ll v=ask(l,p)-C[p]+K[p];
        if(v<0) flag=1;
        if(flag) cout<<"-1\n";
        else cout<<sum<<'\n';
    }
    return 0;
}
````

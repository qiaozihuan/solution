原题意其实已经给出了暴力模拟的思路。那么对于点 $p$，设**覆盖它的线段中，$i+a_i$ 最大为 $q_p$**，则 $p \to [p,q_p]$ 这段的 $f$ 值都为 $0$。

考虑 dp，状态设计为 $\text{dp}_p=\sum\limits_{i>p} f(p,i)$，则有

$$\text{dp}_p = (n-q_p) + \text{dp}_{q_p+1}$$

然后答案就是 $\sum\limits_{i=1}^{n-1} \text{dp}_i$，这个是不带修改 $\mathcal O(n)$ 的做法。

---

考虑修改的 case，首先我们肯定要使得 $a_i'>a_i$，这样才能减小总和。

然后设新的 $i$ 区间为 $[l_i,r_i]$。则 $[l_i,r_i]$ 范围内所有点的后继都有可能更新。

由于 $q_i$ 显然**单调不降**，而我们首先是对一个区间内 $q_i$ 向 $r_i$ 取 $\max$，所以更新的其实是一个 $[l_i,r_i]$ 前缀，设该前缀为 $[l_i,R_i]$。

考虑这次更新对于 $[1,l_i)$ 的影响。那我们把 $q_p+1$ 视作 $p$ 的父亲，则这样连边会形成一个树形结构。

修改一个 $x \in [l_i,R_i]$ 的贡献是 $(\text{dp}_{x'}-\text{dp}_x)\text{siz}_x$，其中 $\text{siz}_x$ 表示 $x$ 的子树大小，因为它子树内的点都可以来到 $x$。而 $\text{dp}_{x'} = n-r_i+\text{dp}_{r_i+1}$。

那我们稍微加速一下，整个区间 $[l_i,R_i]$ 的贡献就是

$$(n-r_i+\text{dp}_{r_i+1})\sum\limits_{x=l_i}^{R_i}\text{siz}_x-\sum\limits_{x=l_i}^{R_i} \text{dp}_x \text{siz}_x$$

似乎这样子就做完了，但是真的做完了吗？

如果区间 $[l_i,R_i]$ 也存在 $p \to q_p$ 结构怎么办，似乎会算重复。那我们是不是可以只对 $p<l_i$ 的点连边，这样就不重复了。

由于 $R_i$ 显然**单调不降**，用一个指针是容易维护的。连一条边总是 $\mathcal O(1)$ 的。

懒懒的我使用懒懒的 BIT。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=1000005;
int n,x,l,r,R,ans,mn,siz[N],a[N],q[N],dp[N],t1[N],t2[N];

int lb(int x){return x&-x;}
void upd(int t[N],int p,int v){for(;p<=n;p+=lb(p))t[p]+=v;}
int que(int t[N],int p){int re=0;for(;p;p-=lb(p))re+=t[p];return re;}
int ask(int t[N],int l,int r){return que(t,r)-(l>1?que(t,l-1):0);}

signed main(){
    freopen("azusa.in","r",stdin);
    freopen("azusa.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>x;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        q[ max(1ll,i-a[i]) ]=max(q[ max(1ll,i-a[i]) ],min(n,i+a[i]));
        siz[i]=1;
    }
    for(int i=1;i<=n;i++)q[i]=max(q[i],q[i-1]);
    for(int i=n-1;i;i--){
        dp[i]=n-q[i]+dp[ q[i]+1 ];
        ans+=dp[i];
    }
    for(int i=1;i<=n;i++)
        upd(t1,i,siz[i]),upd(t2,i,dp[i]*siz[i]);
    mn=ans;
    for(int i=1,cur=1;i<=n;i++){
        if(x<=a[i])continue;
        l=max(1ll,i-x),r=min(n,i+x);
        while(R<r&&q[R+1]<r)++R;
        while(cur<l){
            siz[ q[cur]+1 ]+=siz[cur];
            upd(t1,q[cur]+1,siz[cur]);
            upd(t2,q[cur]+1,siz[cur]*dp[ q[cur]+1 ]);
            cur++;
        }
        if(R>=l)mn=min(mn,ans+(n-r+dp[r+1])*ask(t1,l,R)-ask(t2,l,R));
    }
    cout<<mn;
}
```

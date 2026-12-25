好玩的题，来写题解。

首先我们注意到，如果我们确定了左端点，那么右端点越小，价值越小。

考察固定右端点是否有类似的性质。假设我们现在取的是 $[l,r]$，变成 $[l+1,r]$ 的时候，价值减少了 $\sum\limits_{i=l}^r v_i(f_{i-l+1}-f_{i-l})$，这个减少量是非负的。

所以，我们可以给出结论：**对于两个合法区间 $[l,r] \sube [l^\prime,r^\prime]$，选 $[l^\prime,r^\prime]$ 不如选 $[l,r]$**。

好，接下来考虑怎么样求出“极小合法区间”，就是不包含任何其他合法区间的合法区间。延续刚刚固定端点的想法，考虑到一个右端点至多对应一个合法区间，我们可以求出 $l_i$ 表示 $[l_i,i]$ 是 $i$ 作为右端点时的极小合法区间。不存在就设 $l_i=-1$。

对于 $i \in [l,r]$，我们说 $i$ 对 $[l,r]$ 是坏的，当且仅当 $c_i$ 这个颜色没有被 $[l,r]$ 完全包含。令 $v_{l,r}$ 是 $[l,r]$ 种坏下标的个数。显然 $[l,r]$ 合法当且仅当 $v_{l,r}=0$。

怎么算 $v_{l,r}$ 呢？令 $fir_c$ 和 $lst_c$ 为 $c$ 这个颜色在序列中第一次出现 / 最后一次出现的位置。注意到，如果 $[fir_c,lst_c] \in [l,r]$，那么 $c$ 对 $[l,r]$ 的贡献就是 $0$。**这里出现了一个区间包含的形式，非常像二维偏序，再加上“固定右端点”天然具有可以扫描线的特点，考虑用扫描线来求出 $v_{l,r}$**。当 $r \rightarrow r+1$ 的时候，所有的 $v_{l,r}$ 都加一。但是，如果 $lst_{c_{r+1}}=r+1$，那么对于包含 $[fir_c,lst_c]$ 的区间，$c$ 的贡献理应是 $0$。这些区间一共有 $cnt_c$ 次“错误的”加一操作，我们就理应对于 $i \in [1,lst_c]$，把它们的 $v_{i,r}$ 都减掉 $cnt_c$，这里的 $cnt_c$ 表示 $c$ 这个颜色在整个序列中的出现次数。观察到上述操作是区间加减。然后，我们要找到最大的 $i$ 使得 $v_{i,r} = 0$。考虑到 $v_{l,r} \ge 0$，有一个经典的 trick 是维护区间最小值和最靠右（最大）的取到区间最小值的下标（别的类似的题里一般是最小值个数）。然后我们注意到上述的所有操作都可以用线段树维护。我们求出了 $l_i$。

然后，通过 $l_i$，我们尝试求出所有的极小合法区间。注意到如果 $i<j,l_i \ge l_j$ 那么 $[l_j,j]$ 就不是极小合法区间。我们就可以令 $l_j \rightarrow -1$。这一步是容易注意到且简单的。

考察极小合法区间的性质。我们注意到：**极小合法区间两两不交。**

为什么？考虑两个合法区间 $[x,y]$ 与 $[z,w]$ 满足 $x < z \le y < w$。考察所有出现在 $[z,y]$ 的颜色，显然其只能出现在 $[z,y]$ 种，不然 $[x,y]$ 和 $[z,w]$ 至少有一个是不合法的。那么容易注意到 $[z,y]$ 是合法的，这与 $[x,y]$ 与 $[z,w]$ 的极小性相矛盾，得证！

根据这条性质，所有极小区间的之和是 $\mathcal{O}(n)$ 的，我们对于每个极小区间暴力算价值，就得到了答案。

复杂度 $\mathcal{O}(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define lc(p) ((p)<<1)
#define rc(p) ((p)<<1|1)
#define lb(x) ((x)&(-(x)))
using namespace std;
const int N=1e6+7;
int n,fir[N],lst[N],cnt[N];
int c[N],v[N],f[N];
int LP[N];
struct P{
    int val,p;
};
P operator+(const P x,const P y){
    if(x.val==y.val)return x.p<y.p?y:x;
    return (x.val<y.val?x:y);
}
struct SGT{
    struct Node{
        int Tag,Min,Pos;
    }d[N<<2];
    inline void pu(int p){
        d[p].Min=min(d[lc(p)].Min,d[rc(p)].Min);
        if(d[p].Min==d[lc(p)].Min)d[p].Pos=d[lc(p)].Pos;
        if(d[p].Min==d[rc(p)].Min)d[p].Pos=d[rc(p)].Pos;
    }
    inline void Calc(int p,int t){
        d[p].Tag+=t,d[p].Min+=t;
    }
    inline void pd(int p){
        Calc(lc(p),d[p].Tag);Calc(rc(p),d[p].Tag);
        d[p].Tag=0;
    }
    inline void Build(int p,int l,int r){
        d[p].Tag=d[p].Min=0;
        if(l==r)return void(d[p]=(Node){0,0,l});
        int mid=l+r>>1;
        Build(lc(p),l,mid);Build(rc(p),mid+1,r);
        pu(p);
    }
    inline void Add(int p,int l,int r,int L,int R,int dt){
        if(L<=l&&r<=R)return void(Calc(p,dt));
        int mid=l+r>>1;pd(p);
        if(L<=mid)Add(lc(p),l,mid,L,R,dt);
        if(R>mid)Add(rc(p),mid+1,r,L,R,dt);
        pu(p);
    }
    inline P Qry(int p,int l,int r,int L,int R){
        if(L<=l&&r<=R)return (P){d[p].Min,d[p].Pos};
        int mid=l+r>>1;P ret=(P){(int)1e9,0};
        if(L<=mid)ret=ret+Qry(lc(p),l,mid,L,R);
        if(R>mid)ret=ret+Qry(rc(p),mid+1,r,L,R);
        return ret;
    }
}T;
int t[N];
inline void Add(int x,int dt){
    for(int i=x;i;i-=lb(i))t[i]+=dt;
}inline int Qry(int x){int Ans=0;
    for(int i=x;i<=n;i+=lb(i))Ans+=t[i];return Ans;
}
inline ll Calc(int l,int r){
    ll Ans=0;
    for(int i=l;i<=r;i++)Ans+=v[i]*f[i-l+1];
    return Ans;
}
signed main(){
    #ifndef ONLINE_JUDGE
    freopen("interval.in","r",stdin);
    freopen("interval.out","w",stdout);
    #endif
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>c[i];
        if(!fir[c[i]])fir[c[i]]=i;
        lst[c[i]]=i;cnt[c[i]]++;
    }
    for(int i=1;i<=n;i++)cin>>v[i];
    for(int i=1;i<=n;i++)cin>>f[i];
    // for(int i=1;i<=n;i++)cout<<c[i]<<" "<<v[i]<<" "<<f[i]<<endl;
    T.Build(1,1,n);
    for(int r=1;r<=n;r++){
        LP[r]=-1;
        T.Add(1,1,n,1,r,1);
        if(lst[c[r]]==r)T.Add(1,1,n,1,fir[c[r]],-cnt[c[r]]);
        P Q=T.Qry(1,1,n,1,r);
        if(Q.val==0)LP[r]=Q.p;
    }
    for(int i=1;i<=n;i++){
        if(LP[i]==-1)continue;
        if(Qry(LP[i])){LP[i]=-1;continue;}
        Add(LP[i],1);
    }
    ll Min=1e12;
    for(int i=1;i<=n;i++){
        if(LP[i]!=-1)Min=min(Min,Calc(LP[i],i));
    }
    cout<<Min<<endl;
    return 0;
}
```

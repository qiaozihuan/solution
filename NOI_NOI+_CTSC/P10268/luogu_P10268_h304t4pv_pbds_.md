回滚莫队维护并查集的模板题。

首先显然期望转计数，最后把答案除以 $\frac{n(n-1)}{2}$ 即可。

然后这个符卡兼容的传递关系又让我们很自然联想到并查集。

考虑只有一次询问怎么做。以下把符卡称为节点，能力值称为权值，伤害称为贡献。

我们对于每个连通块，维护两个值 $s,t$，$s$ 表示连通块内的权值和，$t$ 表示连通块内的贡献和。初始每个节点都是一个独立的连通块，其 $s$ 值为该节点的权值，$t$ 值为 $0$。

合并两个连通块（不妨设为 $a,b$）的时候，连通块 $a$ 的每个节点都会和连通块 $b$ 的每个节点各产生一次贡献，所以新连通块的 $t$ 值就是 $t_a+t_b+s_as_b$。最后答案就是所有连通块的 $t$ 值之和，别忘了除以 $\frac{n(n-1)}{2}$。

然后有多次询问，但是并查集是可以把路径压缩抛掉做到可撤销的，直接上回滚莫队维护即可。注意要按秩合并，否则复杂度假了。

时间复杂度 $O(m\sqrt{q}\log n)$，注意最优块长是 $\frac{m}{\sqrt{q}}$，不然可能被卡常，以及 $m$ 是 $2\times10^5$，数组不要开小了。

代码巨好写。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const ll mod=1e9+7;
int n,m,q,B;
struct Q{
    int l,r,idx;
}qr[100005];
struct Op{
    int u,v,szv;
    ll s,t,tot;
};
ll ans=0;
struct Dsu{
    int f[100005],sz[100005];
    ll s[100005],t[100005];
    Op op[100005];
    int pt=0;
    int find(int x){
        return x==f[x]?x:find(f[x]);
    }
    void merge(int u,int v){
        int fu=find(u),fv=find(v);
        if(fu!=fv){
            if(sz[fu]<sz[fv])swap(fu,fv);
            op[++pt].u=fu;
            op[pt].v=fv;
            op[pt].szv=sz[fv];
            op[pt].s=s[fu];
            op[pt].t=t[fu];
            op[pt].tot=ans;
            ans=(ans-t[fu]-t[fv]+mod+mod)%mod;
            t[fu]=(t[fu]+t[fv]+s[fu]*s[fv])%mod;
            s[fu]=(s[fu]+s[fv])%mod;
            ans=(ans+t[fu])%mod;
            f[fv]=fu;
            sz[fu]+=sz[fv];
        }
    }
    void undo(){
        f[op[pt].v]=op[pt].v;
        sz[op[pt].u]-=op[pt].szv;
        s[op[pt].u]=op[pt].s;
        t[op[pt].u]=op[pt].t;
        ans=op[pt].tot;
        pt--;
    }
}d;
ll ksm(ll b,ll k){
    ll ans=1;
    while(k){
        if(k&1)ans=ans*b%mod;
        b=b*b%mod;
        k>>=1;
    }
    return ans;
}
ll a[100005];
int u[200005],v[200005],s[100005];
bool cmp(Q a,Q b){
    if(a.l/B==b.l/B)return a.r<b.r;
    return a.l<b.l;
}
void clr(){
    for(int i=1;i<=n;i++)d.f[i]=i,d.sz[i]=1,d.s[i]=a[i],d.t[i]=0;
    d.pt=0;
    ans=0;
}
void add(int x){
    d.merge(u[x],v[x]);
}
int get(int l,int r){
    int p=d.pt;
    for(int i=r-1;i>=l;i--)add(i);
    ll rans=ans*ksm(1ll*n*(n-1)/2%mod,mod-2)%mod;
    while(d.pt>p)d.undo();
    return rans;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>q;
    B=max(1,(int)(m/sqrt(q)));
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)cin>>u[i]>>v[i];
    for(int i=1;i<=q;i++)cin>>qr[i].l>>qr[i].r,qr[i].idx=i;
    sort(qr+1,qr+q+1,cmp);
    int r=0,st=0;
    for(int i=1;i<=q;i++){
        if((qr[i].l/B+1)*B>st){
            st=(qr[i].l/B+1)*B;
            clr();
            r=st-1;
        }
        while(qr[i].r>r)add(++r);
        s[qr[i].idx]=get(qr[i].l,min(st,qr[i].r+1));
    }
    for(int i=1;i<=q;i++)cout<<s[i]<<'\n';
}
```

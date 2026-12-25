本文会运用[另一篇双子树题解](https://www.luogu.com.cn/article/6wa0hvp7)中的一些名词。

我们选择两色中较少的一方，假设是绿色，设有 $G$ 个。显然 $2G<N$（因为 $N$ 是奇数）。

考虑以重心为根重建树，则 $\mathcal S(\mathcal T)$ 只可能是 $\{\text{siz}(u)\} \cup \{0\}$。显然 $G=0$ 这道题是平凡的，我们设 $G>0$。

> 考虑重心的性质，除它以外，任意子树大小都严格小于 $\dfrac{N}{2}$（因为 $N$ 是奇数，不可能有两个重心）。所以 $n-\text{siz}(u) > \dfrac{N}{2} > G$ 不可能作为绿色连通分量。

我们设 $\mathcal C=\{u \mid \text{siz}(u)=G\}$ 表示 $\text{subtree}(u)$ 可能作为绿色连通分量。对于单一的 $u \in \mathcal C$，我们如何计算它的答案？

设 $\text{subtree}(u)$ 中现有绿色结点 $G(u)$ 个。分类讨论结点 $v$ 和 $u$ 的关系（下文 $w$ 为 $v \to \text{fa}(v)$ 的边权）：

+ $u \in \text{subtree}(v)$

那么 $v$ 子树外部有 $K-G(v)$ 个绿色结点需进入，贡献为 $\left(K-G(v) \right) \cdot w$。

+ $v \in \text{subtree}(u)$

考虑最终需要 $\text{siz}(v)$ 个绿色进入，贡献为 $\left(\text{siz}(v)-G(v) \right) \cdot w$。


+ $\text{subtree}(u) \cap \text{subtree}(v) = \varnothing$

考虑 $v$ 内不能留存任何绿色结点，故贡献为 $G(v) \cdot w$。

注意不能重复贡献，**也就是当 $u=v$ 的时候，情况 1 和 2 的贡献一致，但是只能算一次**。

---

拆完贡献我们考虑如何处理。我们套用 [P15710](https://www.luogu.com.cn/problem/P15710) 处理套路，把 $\mathcal C$ 中结点按照 dfs 序排序。对于单次修改（把边权增加 $a$）：

> 我们先认为 $\forall u \in \mathcal C$ 与 $v$ 子树无交，加上 $a \cdot G(v)$；
>
> 然后将 $u \in \text{subtree}(v)$ 的结点加上 $a \cdot (K-G(v))-a \cdot G(v) = a \cdot (K-2G(v))$。这对应一个连续的 dfs 序区间，可以用线段树维护。
>
> 发现 $v \in \text{subtree}(u)$ 的 $u$ 最多会有一个，单点修改 $a \cdot (\text{siz}(v) - G(v)) - a \cdot G(v) = a \cdot (\text{siz}(v) - 2G(v))$。

综上，我们可以在 $\mathcal O(N \log N)$ 的时间复杂度内解决本题，比它的另一个版本简单多了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N=100005;
int n,q,k,C,fa[N],G[N],u[N],v[N],siz[N];
int tim=1,idx[N],anc[N],in[N],out[N],ch[N];
ll O,w[N],tr[N<<2],lzy[N<<2];
bitset<N>isG;
vector<int>e[N];
string s;

void gets(int u,int f){
    siz[u]=1;int mx=0;
    for(int v:e[u])if(v!=f){
        gets(v,u);
        siz[u]+=siz[v];
        mx=max(mx,siz[v]);
    }
    mx=max(mx,n-siz[u]);
    if(mx<=n/2)C=u;
}

void dfs1(int u,int f){
    fa[u]=f,siz[u]=1,G[u]=isG[u];
    for(int v:e[u])if(v!=f){
        dfs1(v,u);
        siz[u]+=siz[v];
        G[u]+=G[v];
    }
}

void dfs2(int u,int f,int cur){
    in[u]=tim;
    if(siz[u]==k){idx[u]=tim++;}
    anc[u]=cur;
    if(siz[u]==k)cur=u;
    for(int v:e[u])if(v!=f)dfs2(v,u,cur);
    out[u]=tim;
}

void pushdown(int x){
    if(!lzy[x])return;
    ll&v=lzy[x];
    tr[x<<1]+=v,lzy[x<<1]+=v;
    tr[x<<1|1]+=v,lzy[x<<1|1]+=v;
    v=0;
}

void modify(int x,int l,int r,int ql,int qr,ll v){
    if(ql<=l&&r<=qr){tr[x]+=v,lzy[x]+=v;return;}
    pushdown(x);int m=l+r>>1;
    if(ql<=m)modify(x<<1,l,m,ql,qr,v);
    if(qr>m)modify(x<<1|1,m+1,r,ql,qr,v);
    tr[x]=min(tr[x<<1],tr[x<<1|1]);
}

void add(int v,ll a){
    O+=a*G[v];
    if(in[v]<out[v])modify(1,1,tim-1,in[v],out[v]-1,a*(k-2ll*G[v]));
    if(~anc[v]){
        int i=idx[anc[v]];
        modify(1,1,tim-1,i,i,a*(siz[v]-2ll*G[v]));
    }
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n>>s;
    for(int i=1;i<n;i++){
        cin>>u[i]>>v[i]>>w[i];
        e[u[i]].push_back(v[i]);
        e[v[i]].push_back(u[i]);
    }
    int cnt=0;
    for(char c:s)if(c=='G')cnt++;
    if(cnt>n/2){
        for(int i=1;i<=n;i++)isG[i]=(s[i-1]=='B');
        k=n-cnt;
    }else{
        for(int i=1;i<=n;i++)isG[i]=(s[i-1]=='G');
        k=cnt;
    }
    cin>>q;
    if(k==0){
        while(q--)cout<<"0\n";
        return 0;
    }
    gets(1,0),dfs1(C,0),dfs2(C,0,-1);
    for(int i=1;i<n;i++){
        if(fa[u[i]]==v[i])ch[i]=u[i];
        else ch[i]=v[i];
        add(ch[i],w[i]);
    }
    ll a=0;
    for(int i=1,ei;i<=q;i++){
        cin>>ei>>a;
        add(ch[ei],a);
        cout<<tr[1]+O<<'\n';
    }
}
```

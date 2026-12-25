### 题意简述
给定一棵大小为 $n$ 的树，$q$ 次询问，每次给定 $l$ 和 $r$，求在编号 $[l, r]$ 中选取 $k$ 个点，它们的 LCA 的深度最大是多少。$k$ 为定值，$q \leq 10^5$，$n \leq 10^5$，时间限制 $7$ 秒。

### 解法一：

树上莫队。每个点维护其子树内有多少个点再区间内。每次加一个点就将祖先全部 `+1`，并更新合法的最大深度，可以用树剖 + 线段树维护，链加、单点查。每次删点时无法求最大深度，考虑上回滚莫队。时间复杂度 $O(n \sqrt n \log^2 n)$，无法通过。

考虑优化，改为单点加、区间查。每次更新答案就在到根链上倍增，找到最浅的一个子树内点数 $< k$
的点。因为有倍增 + 区间查，时间复杂度仍然是 $O(n \sqrt n \log ^2 n)$，用树状数组维护可减小常数。

考虑用 **重儿子 ——> 自己 ——> 轻儿子** 的方式进行树剖标号，设结点子树对应的 `dfn` 序区间为 $[l_i,r_i]$，对于同一条重链上的点，其 $l_i$ 都是相同的。

进行如下维护：

每加入一个点 $u$，执行单点加，然后跳链顶，用一个数组 $c_i$ 维护每个链顶结点的子树内点数，对 $u$ 到根链上的链顶结点的 $c_i$ 加 $1$。

查询时跳到第一个 $c_v \geq k$ 的链顶结点 $v$，最深的子树内点数 $\geq k$ 的点一定再 $v$ 的重链上。由于重链上的点 $l_i$ 相同，可以在树状数组上倍增求出最小的满足要求的 $r$，然后自链顶 $v$ 从上往下倍增出最深的 $r_i \geq r$ 的点，更新答案。

加点和查询的所有操作都是 $O(\log n)$ 的，总时间复杂度 $O(n \sqrt n \log n)$，可以通过本题。

---
### 解法二：

考虑按子树大小分块。

- $s_u \geq B$

  将原树按 `dfn` 序拍到可持久化线段树上。

  对每个询问二分答案，`check` 当前深度 $s_u \geq B$ 的点中是否存在子数内编号在 $[l,r]$ 中的数 $\geq k$ 的点，用可持久化线段树查询。

  时间复杂度 $O(\frac{nq}{B}\log^2 n)$。

- $s_u <B$

  按编号扫描线。

  加入当前点 $i$，暴力跳子树大小 $< B$ 的祖先，对每个祖先更新满足编号区间 $[l_u,i]$ 在 $u$ 子树中的点 $\geq k$ 的最大左端点 $l_u$，用双指针维护，对 $l_u$ 的前缀与当前深度 `chkmx`。

  每个点跳不超过 $B$ 个祖先，最多执行 $O(n B)$ 次 `chkmx`，用分块平衡复杂度，改为单点修改、区间查，时间复杂度 $O(nB+q\sqrt n)$。

取 $B = \sqrt {n} \log n$，总时间复杂度 $O(n\sqrt {n} \log n )$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=1e5+5;
int n,q,k,x,y,B,len;
int mx[M],val[M];
int ans[M],lst[M],nxt[M],sum[M],suf[M];
int fa[M],dfn[M],mp[M],num,s[M],dep[M];
struct node{int l,r,id;}a[M];
struct two{int l,id;};
vector<int>e[M],g[M],lm[M],cnt[M],f[M];
vector<two>scan[M];
inline int chkmn(int x,int y){return dfn[x]<dfn[y]?x:y;}
inline void dfs(int x,int fx){
    dfn[x]=++num,mp[num]=x,fa[x]=fx,s[x]=1,dep[x]=dep[fx]+1;
    for(auto y:e[x])if(fx^y)dfs(y,x),s[x]+=s[y];
}
namespace SGT{
    int root[M],c[M*20],ls[M*20],rs[M*20],cnt=0;
    #define mid ((l+r)>>1)
    inline void up(int p){c[p]=c[ls[p]]+c[rs[p]];}
    inline void add(int &p1,int p2,int l,int r,int x,int val){
        p1=++cnt,c[p1]=c[p2],ls[p1]=ls[p2],rs[p1]=rs[p2];
        if(l==r)return c[p1]+=val,void();
        if(x<=mid)add(ls[p1],ls[p2],l,mid,x,val);
        else add(rs[p1],rs[p2],mid+1,r,x,val);
        up(p1);
    }
    inline int qr(int p1,int p2,int l,int r,int x,int y){
        if(x<=l&&r<=y)return c[p2]-c[p1];
        int res=0;
        if(x<=mid)res+=qr(ls[p1],ls[p2],l,mid,x,y);
        if(y>mid)res+=qr(rs[p1],rs[p2],mid+1,r,x,y);
        return res;
    }
    #undef mid
}
inline bool check(int mid,int l,int r){
    for(auto x:g[mid]){
        int val=SGT::qr(SGT::root[dfn[x]-1],SGT::root[dfn[x]+s[x]-1],1,n,l,r);
        if(val>=k)return 1;
    }
    return 0;
}
inline int binary(int x,int y){
    int l=1,r=n,ans=1;
    while(l<=r){
        int mid=((l+r)>>1);
        if(check(mid,x,y))l=mid+1,ans=mid;
        else r=mid-1;
    }
    return ans;
}
inline void process(int x){
    int y=x;
    while(s[x]<B&&x){
        sum[x]++;
        nxt[x]++;
        cnt[x][nxt[x]]=cnt[x][nxt[x]-1]+1;
        lm[x][nxt[x]]=y;
        while(sum[x]-cnt[x][lst[x]]>=k&&lst[x]<nxt[x]){
            if(sum[x]-cnt[x][lst[x]+1]>=k)lst[x]++;
            else break;
        }
        if(sum[x]>=k){
            int z=lm[x][lst[x]+1];
            val[z]=max(val[z],dep[x]);
            mx[(z-1)/len+1]=max(mx[(z-1)/len+1],dep[x]);
        }
        x=fa[x];
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q>>k;
    len=sqrtl(n);
    B=sqrtl(n*__lg(n));//此块长能过，暂时不改
    for(int i=1;i<n;i++)cin>>x>>y,e[x].emplace_back(y),e[y].emplace_back(x);
    for(int i=1;i<=q;i++)cin>>a[i].l>>a[i].r,a[i].id=i,scan[a[i].r].push_back((two){a[i].l,i});
    dfs(1,0);
    for(int i=1;i<=n;i++)if(s[i]>=B)g[dep[i]].emplace_back(i);
    for(int i=1;i<=n;i++)SGT::add(SGT::root[i],SGT::root[i-1],1,n,mp[i],1);
    for(int i=1;i<=q;i++)ans[i]=max(ans[i],binary(a[i].l,a[i].r));
    for(int i=1;i<=n;i++)
        if(s[i]<B){
            lm[i].resize(s[i]+1);
            cnt[i].resize(s[i]+1);
        }
    for(int i=1;i<=n;i++){
        process(i);
        for(auto x:scan[i]){
            for(int j=x.l,MX=min(((x.l-1)/len+1)*len,n);j<=MX;j++)ans[x.id]=max(ans[x.id],val[j]);
            for(int j=(x.l-1)/len+2,MX=(n-1)/len+1;j<=MX;j++)ans[x.id]=max(ans[x.id],mx[j]);
        }
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
    return 0;
}
```
---
upd：感谢 @Tomle 指出的错误。

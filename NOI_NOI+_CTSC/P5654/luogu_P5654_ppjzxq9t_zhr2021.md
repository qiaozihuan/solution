## [P5654 基础函数练习题](https://www.luogu.com.cn/problem/P5654)
题意很简明。与最大值有关，考虑对 $p$ 建出大根笛卡尔树，套路化地拆开一层，求 $F(l,m-1)$ 和 $F(m+1,r)$。这两个区间在大根笛卡尔树上形成一个前后缀，那么我们考虑维护前后缀的 $F$ 值。

设当前节点为 $u$，左右儿子为 $ls_u,rs_u$，$u$ 统辖 $[l_u,r_u]$。先考虑前缀 $F(l_u,i)$ 的值如何维护。

显然当 $i\le u-1$ 时 $F(l_u,i)$ 的值可以直接从 $ls_u$ 继承上来，不会发生改变，$F(l_u,i),i\ge u$ 的值会变成 $\max(F(l_u,u-1),F(u+1,i))+w_u$，也就是从 $rs_u$ 继承上来后再对 $F(l_u,u-1)$ 取 $\max$ 再加上 $w_u$，特别地，$F(l_u,u)=\max(F(l_u,u-1),0)+w_u$。类似地维护后缀 $F$ 值。

上线段树，支持区间加，区间对一个数取 $\max$，单点查询，seg-beats 解决。把所有询问离线下来挂到笛卡尔树上，在线段树上操作即可，时间复杂度 $O(n\log^2 n)$。（有能不用 seg-beats 的解法吗？求教）

细节：当一个节点没有两个儿子时，要记得对 $0$ 取 $\max$。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pll pair<int,int>
#define fi first
#define se second
#define abs(x) ((x)<0?(-(x)):(x))
#define min(x,y) ((x)<(y)?(x):(y))
#define max(x,y) ((x)>(y)?(x):(y))
using namespace std;
const int N=5e5+8,mod=998244353;
const ll inf=0x3f3f3f3f3f3f3f3f;
struct Node{
    ll ifi,ise;
    ll tad,tmx;
};
struct sgt{
    #define ls p<<1
    #define rs p<<1|1
    #define mid ((l+r)>>1)
    Node tr[N<<2];
    void mkadd(int p,ll v){
        tr[p].ifi+=v;
        if(tr[p].ise!=inf) tr[p].ise+=v;
        tr[p].tad+=v;
        if(tr[p].tmx!=-inf) tr[p].tmx+=v; 
    }
    void mkmax(int p,ll v){
        if(v<=tr[p].ifi) return;
        tr[p].ifi=v;
        tr[p].tmx=v;
    }
    void pushdown(int p){
        if(tr[p].tad){
            mkadd(ls,tr[p].tad);
            mkadd(rs,tr[p].tad);
            tr[p].tad=0;
        }
        if(tr[p].tmx!=-inf){
            mkmax(ls,tr[p].tmx);
            mkmax(rs,tr[p].tmx);
            tr[p].tmx=-inf;
        }
    }
    void pushup(int p){
        if(tr[ls].ifi<tr[rs].ifi){
            tr[p].ifi=tr[ls].ifi;
            tr[p].ise=min(tr[ls].ise,tr[rs].ifi);
        }
        if(tr[ls].ifi>tr[rs].ifi){
            tr[p].ifi=tr[rs].ifi;
            tr[p].ise=min(tr[ls].ifi,tr[rs].ise);
        }
        if(tr[ls].ifi==tr[rs].ifi){
            tr[p].ifi=tr[ls].ifi;
            tr[p].ise=min(tr[ls].ise,tr[rs].ise);
        }
    }
    void build(int l,int r,int p){
        tr[p].tad=0;tr[p].tmx=-inf;
        tr[p].ifi=0;tr[p].ise=inf;
        if(l>=r) return;
        build(l,mid,ls);
        build(mid+1,r,rs);
    }
    void add(int l,int r,int p,const int &s,const int &t,const ll &v){
        if(s>t) return;
        if(s<=l&&r<=t){
            mkadd(p,v);
            return;
        }
        pushdown(p);
        if(s<=mid) add(l,mid,ls,s,t,v);
        if(mid<t) add(mid+1,r,rs,s,t,v);
        pushup(p);
    }
    void covmax(int l,int r,int p,const int &s,const int &t,const ll &v){
        if(s>t||v<=tr[p].ifi) return;
        if(s<=l&&r<=t&&v<=tr[p].ise){
            mkmax(p,v);
            return;
        }
        pushdown(p);
        if(s<=mid) covmax(l,mid,ls,s,t,v);
        if(mid<t) covmax(mid+1,r,rs,s,t,v);
        pushup(p);
    }
    ll qry(int l,int r,int p,const int &s){
        if(l>=r) return tr[p].ifi;
        pushdown(p);
        if(s<=mid) return qry(l,mid,ls,s);
        else return qry(mid+1,r,rs,s);
    }
    #undef ls
    #undef rs
    #undef mid
}pre,suf;
int n,m;
ll w[N];
int p[N];
int ls[N],rs[N],l[N],r[N];
vector<pair<pll,int> > q[N];
ll ans[N];
void dfs(int u){
    l[u]=r[u]=u;
    if(ls[u]){
        dfs(ls[u]);
        l[u]=l[ls[u]];
    }
    if(rs[u]){
        dfs(rs[u]);
        r[u]=r[rs[u]];
    }
    if(!ls[u]&&!rs[u]){
        pre.add(1,n,1,u,u,w[u]);
        suf.add(1,n,1,u,u,w[u]);
        return;
    }
    if(!rs[u]){
        for(auto now:q[u]){
            ll fl=suf.qry(1,n,1,now.fi.fi);
            ans[now.se]=w[u]+max(fl,0ll);
        }
        suf.covmax(1,n,1,l[u],u,0ll);//就是这里要对 0 取 max
        suf.add(1,n,1,l[u],u,w[u]);
        ll fl=pre.qry(1,n,1,u-1);
        pre.add(1,n,1,u,u,max(0ll,fl)+w[u]);
    }
    if(!ls[u]){
        for(auto now:q[u]){
            ll fr=pre.qry(1,n,1,now.fi.se);
            ans[now.se]=w[u]+max(0ll,fr);
        }
        pre.covmax(1,n,1,u,r[u],0ll);
        pre.add(1,n,1,u,r[u],w[u]);
        ll fr=suf.qry(1,n,1,u+1);
        suf.add(1,n,1,u,u,max(0ll,fr)+w[u]);
    }
    if(ls[u]&&rs[u]){
        for(auto now:q[u]){
            ll fl=suf.qry(1,n,1,now.fi.fi),fr=pre.qry(1,n,1,now.fi.se);
            ans[now.se]=max(fl,fr)+w[u];
        }
        ll res;
        res=pre.qry(1,n,1,u-1);
        pre.covmax(1,n,1,u,r[u],res);
        pre.add(1,n,1,u,r[u],w[u]);
        res=suf.qry(1,n,1,u+1);
        suf.covmax(1,n,1,l[u],u,res);
        suf.add(1,n,1,l[u],u,w[u]);
    }
}
int mxi[N][20],lg2[N];
int qry(int l,int r){
    int len=lg2[r-l+1];
    return p[mxi[l][len]]>p[mxi[r-(1<<len)+1][len]]?
             mxi[l][len]:   mxi[r-(1<<len)+1][len];
}
int stk[N],top;
void work(){
	cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>p[i];
    for(int i=1;i<=n;i++) cin>>w[i];
    for(int i=2;i<=n;i++)lg2[i]=lg2[i>>1]+1;
    for(int i=n;i>=1;i--){
        mxi[i][0]=i;
        for(int j=1;i+(1<<j)-1<=n;j++){
            mxi[i][j]=p[mxi[i][j-1]]>p[mxi[i+(1<<(j-1))][j-1]]?
                        mxi[i][j-1]:   mxi[i+(1<<(j-1))][j-1];
        }
    }
    pre.build(1,n,1);
    suf.build(1,n,1);
    for(int i=1;i<=n;i++){
        while(top&&p[stk[top]]<p[i]) ls[i]=stk[top--];
        if(top) rs[stk[top]]=i;
        stk[++top]=i;
    }
    for(int i=1;i<=m;i++){
        int l,r;cin>>l>>r;
        if(l==r) ans[i]=w[l];
        else{
            int p=qry(l,r);
            q[p].push_back({{l,r},i});
        }
    }
    dfs(stk[1]);
    for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int id,T=1;
	while(T--){
		work();
	}
	return 0;
}
```

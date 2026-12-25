# 题意

给定 $n$ 个点，进行 $m$ 次操作。第 $i$ 次操作建立在版本 $k$ 的基础上：

1. 合并两个集合。
2. 单点删除。
3. 单点移动到另一个集合。
4. 求两点是否在同一个集合里。
5. 求某个集合大小。

# 思路

由于有版本的限制，考虑建立版本树，连边 $(k_i,i)$，然后从 $0$ 开始跑 dfs，过程中需要维护可撤销并查集。

其他操作比较简单，我们来考虑操作 $4$ 怎么做。对于这个点 $u$，我们不显式地移动它，而是新建立一个点 $v$ 替代 $u$。具体地，我们将 $v$ 合并到集合 $rt_b$ 里，$siz_{rt_b}\gets siz_{rt_b}+1,siz_{rt_a}\gets siz_{rt_a}-1$，同时，将 $u$ 的编号 $r_u$ 修改为 $v$（也就是说，我们每次访问 $u$，应该访问的是 $r_u$，表示它真正在哪里）。

然后操作 $2$ 就是 $r_u\gets 0$。

需要注意一下，可撤销并查集不能路径压缩，应该按大小合并。

时间复杂度：$O((n+m)\log (n+m))$。

Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e6+16;
struct graph{
    int nxt,to;
    graph(const int &A=0,const int &B=0):nxt(A),to(B){}
};
struct his{
    int type,idx,v;//0->par,1->siz,2->r
    his(const int &A=0,const int &B=0,const int &C=0):type(A),idx(B),v(C){}
};
int n,m,k,tot,top;
int hd[MAXN],op[MAXN],a[MAXN],b[MAXN],ans[MAXN],r[MAXN<<1],par[MAXN<<1],siz[MAXN<<1];
graph edge[MAXN];
his stk[MAXN<<2];
void add(const int &u,const int &v){
    edge[++tot]=graph(hd[u],v);
    hd[u]=tot;
    return;
}
void init(){
    for(int i=1;i<=n+m;i++){
        par[i]=r[i]=i;
        siz[i]=1;
    }
    return;
}
int sfind(const int &x){return par[x]==x?x:sfind(par[x]);}
void smerge(int x,int y){
    x=sfind(x),y=sfind(y);
    if(x==y) return;
    if(siz[x]<siz[y]) swap(x,y);
    stk[++top]=his(1,x,siz[x]);
    siz[x]+=siz[y];
    stk[++top]=his(0,y,par[y]);
    par[y]=x;
    return;
}
void solve1(const int &u){
    if(!r[a[u]]||!r[b[u]]) return;
    smerge(r[a[u]],r[b[u]]);
    return;
}
void solve2(const int &u){
    if(!r[a[u]]) return;
    int v=sfind(r[a[u]]);
    stk[++top]=his(1,v,siz[v]);
    siz[v]--;
    stk[++top]=his(2,a[u],r[a[u]]);
    r[a[u]]=0;
    return;
}
void solve3(const int &u){
    if(!r[a[u]]||!r[b[u]]) return;
    int x=sfind(r[a[u]]),y=sfind(r[b[u]]);
    if(x==y) return;
    stk[++top]=his(1,x,siz[x]);
    siz[x]--;
    stk[++top]=his(1,y,siz[y]);
    siz[y]++;
    stk[++top]=his(2,a[u],r[a[u]]);
    par[u+n]=y;
    r[a[u]]=u+n;
    return;
}
void solve4(const int &u){
    if(!r[a[u]]||!r[b[u]]){
        ans[u]=0;
        return;
    }
    ans[u]=sfind(r[a[u]])==sfind(r[b[u]]);
    return;
}
void solve5(const int &u){
    if(!r[a[u]]){
        ans[u]=0;
        return;
    }
    ans[u]=siz[sfind(r[a[u]])];
    return;
}
void dfs(const int &u){
    int v,ttop=top;
    if(op[u]==1) solve1(u);
    else if(op[u]==2) solve2(u);
    else if(op[u]==3) solve3(u);
    else if(op[u]==4) solve4(u);
    else if(op[u]==5) solve5(u);
    for(int i=hd[u];i;i=edge[i].nxt){
        v=edge[i].to;
        dfs(v);
    }
    while(top>ttop){
        if(stk[top].type==0) par[stk[top].idx]=stk[top].v;
        else if(stk[top].type==1) siz[stk[top].idx]=stk[top].v;
        else r[stk[top].idx]=stk[top].v;
        top--;
    }
    return;
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    init();
    for(int i=1;i<=m;i++){
        cin>>op[i]>>k>>a[i];
        if(op[i]==1||op[i]==3||op[i]==4) cin>>b[i];
        add(k,i);
    }
    dfs(0);
    for(int i=1;i<=m;i++){
        if(op[i]==4){
            if(ans[i]) cout<<"Yes\n";
            else cout<<"No\n";
        }
        else if(op[i]==5) cout<<ans[i]<<'\n';
    }
    return 0;
}
```

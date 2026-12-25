从某个用户的神秘建议降橙题单过来的。

前置知识：DFS 序、线段树、线性基。

遇到子树查询首先就是把树拍成 DFS 序变成序列查询。

然后就是线段树维护线性基板子题了。具体来说，线性基是可合并的，而且有修改操作，所以可以用线段树维护（如果没修改操作甚至可以用前缀线性基单 $\log$ 维护）。并且因为这题 $n$ 和 $V$ 很小，时限还这么大，可以直接 $O(\log^2 V)$ 合并。然后查询第 $k$ 小异或值也是平凡的，只需要从上到下扫，判断这一位选 $0$ 还是选 $1$ 即可。时间复杂度 $O((n+q)\log n\log^2 V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int>g[100005];
int fa[100005],lst[100005],dfn[100005],rnk[100005];
int n,cnt;
void dfs(int u){
    dfn[u]=++cnt,rnk[cnt]=u;
    for(auto v:g[u]){
        if(v==fa[u])continue;
        fa[v]=u;
        dfs(v);
    }
    lst[u]=cnt;
}
int p[132005],t[132005][21],f[21];
void modify(int k,int l,int r,int x,int v){
    if(l==r){
        p[k]=v;
        for(int i=0;i<=20;i++)t[k][i]=(i==__lg(p[k])?p[k]:0);
        return;
    }
    int mid=l+r>>1;
    if(x<=mid)modify(k<<1,l,mid,x,v);
    else modify(k<<1|1,mid+1,r,x,v);
    for(int i=0;i<=20;i++)t[k][i]=t[k<<1][i];
    for(int i=20;~i;i--){
        if(!t[k<<1|1][i])continue;
        int c=t[k<<1|1][i];
        while(c){
            if(t[k][__lg(c)])c^=t[k][__lg(c)];
            else{t[k][__lg(c)]=c;break;}
        }
    }
}
void merg(int k,int l,int r,int x,int y){
    if(l>=x&&r<=y){
        for(int i=20;~i;i--){
            if(!t[k][i])continue;
            int c=t[k][i];
            while(c){
                if(f[__lg(c)])c^=f[__lg(c)];
                else{f[__lg(c)]=c;break;}
            }
        }
        return;
    }
    int mid=l+r>>1;
    if(x<=mid)merg(k<<1,l,mid,x,y);
    if(mid<y)merg(k<<1|1,mid+1,r,x,y);
}
int qry(int u,int x){
    x--;
    for(int i=0;i<=20;i++)f[i]=0;
    merg(1,1,n,dfn[u],lst[u]);
    int ans=0,wgt=1;
    for(int i=0;i<=20;i++)if(f[i])wgt<<=1;
    if(x>=wgt)return -1;
    for(int i=20;~i;i--)if(f[i])wgt>>=1,ans=(x&wgt)?max(ans,ans^f[i]):min(ans,ans^f[i]);
    return ans;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int c;
    cin>>n>>c;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1);
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        modify(1,1,n,dfn[i],x);
    }
    int q;
    cin>>q;
    while(q--){
        int op,u,x;
        cin>>op>>u>>x;
        if(op==1)modify(1,1,n,dfn[u],x);
        else cout<<qry(u,x)<<'\n';
    }
}
```

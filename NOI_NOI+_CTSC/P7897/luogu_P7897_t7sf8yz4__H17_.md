## 题目分析

感觉这个加边套路我不太熟悉啊。

考虑暴力 DP 是啥，肯定是 $f_u$ 表示以 $u$ 为根的权值是啥。转移就是 $f_u=a_u+x+\sum\limits_{v\in son_u}\max(f_v,0)$。

首先把询问离线下来，按照 $x$ 升序处理。你发现这时候 $f$ 随着时间单调递增。你把边取 $0$ 视为边没连接，你考虑一条边啥时候开始转移。这里设 $siz_u,val_u$ 表示当前 $u$ 的子树大小和权值和（注意这里是动态的，没有合并的连通块不计入），$f_u=val_u+x\times siz_u\ge 0$，也就是 $x+\lfloor\frac{val_u}{siz_u}\rfloor\ge 0$。你考虑用堆维护这个 $\lfloor\frac{val_u}{siz_u}\rfloor$（注意 C++ 的除法是向零取整），每次动态更新点的权值。但是你考虑查询的点不一定是一个联通块的根，所以你还得维护一下每个点的 $val,siz$，这个你直接合并的时候对上一个连通块里的部分做链加单点查询（这个可以转化成单点加子树查），然后树状数组即可。

时间是 $O(n\log n+m\log(n+m))$ 的。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
using namespace std;
constexpr int N=1e6+1;
int n,q,a[N],dsufa[N],fa[N],siz[N],dfn[N],lstd[N],dtot,bit[N][2],ans[N];
vector<int>e[N];
vector<array<int,3> >queries;
__gnu_pbds::priority_queue<array<int,2> >heap;
__gnu_pbds::priority_queue<array<int,2> >::point_iterator pit[N];
int floordiv(int x,int y){
    if(y<0)
        x=-x,y=-y;
    if(x>0)
        return x/y;
    else
        return-((-x+y-1)/y);
}
void init_dsu(){
    for(int i=0;i<=n;i++)
        dsufa[i]=i;
    return;
}
int findfa(int u){
    return dsufa[u]==u?u:(dsufa[u]=findfa(dsufa[u]));
}
void dfs(int u){
    dfn[u]=(++dtot);
    for(auto v:e[u])
        dfs(v);
    lstd[u]=dtot;
    return;
}
#define lowbit(x) ((x)&(-(x)))
void add(int u,int v0,int v1){
    for(;u<=n;u+=lowbit(u))
        bit[u][0]+=v0,bit[u][1]+=v1;
    return;
}
array<int,2>qry(int u){
    int ret0=0,ret1=0;
    for(;u;u-=lowbit(u))
        ret0+=bit[u][0],ret1+=bit[u][1];
    return{ret0,ret1};
}
#undef lowbit
array<int,2>query(int x){
    auto[a,b]=qry(lstd[x]);
    auto[c,d]=qry(dfn[x]-1);
    return{a-c,b-d};
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>q;
    for(int i=2;i<=n;i++){
        cin>>fa[i];
        e[fa[i]].push_back(i);
    }
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1,u,x;i<=q;i++){
        cin>>u>>x;
        queries.push_back({i,u,x});
    }
    sort(queries.begin(),queries.end(),[](array<int,3>a,array<int,3>b)->bool{
        return a[2]<b[2];
    });
    dfs(1);
    init_dsu();
    for(int i=1;i<=n;i++){
        siz[i]=1;
        add(dfn[i],a[i],siz[i]);
        if(fa[i])
            add(dfn[fa[i]],-a[i],-siz[i]);
        if(i!=1)
            pit[i]=heap.push({floordiv(a[i],siz[i]),i});
    }
    for(auto[id,pt,x]:queries){
        while(!heap.empty()&&x+heap.top()[0]>=0){
            auto[val,u]=heap.top();
            heap.pop();
            int fath=findfa(fa[u]);
            add(dfn[fa[u]],a[u],siz[u]);
            if(fa[fath]){
                add(dfn[fa[fath]],-a[u],-siz[u]);
                heap.modify(pit[fath],{floordiv(a[fath]+=a[u],siz[fath]+=siz[u]),fath});
            }
            dsufa[u]=fath;
        }
        auto[val,sz]=query(pt);
        ans[id]=val+sz*x;
    }
    for(int i=1;i<=q;i++)
        println("{}",ans[i]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```

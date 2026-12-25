花了 0 秒钟想到了做法，十分钟以内闪击。

显然，这个题目是可以整体二分的。

考虑怎么维护每种颜色出现次数相同，显然，这是可以和哈希的，维护每个点到根的链上的哈希和，那么，计算一条路线上的哈希和是简单的。

然后在整体二分的时候移动指针，就直接利用 dfn 序区间加单点查，直接树状数组即可。

然后就可以写出代码，这里偷懒，写了 $\log^2$ 的，可以使用主席树加上预处理 lca 优化到单 $\log$。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 201114
mt19937 rd(time(0));
int n,q,c[N],hsh[N],ans[N],pos,dfn[N],low[N],idx,f[N][21],dep[N];
vector<int>to[N],gua[N];
int lowbit(int x){return x&(-x);}
struct stu{int u1,u2,v1,v2;}ak[N];
struct treearray{
    int c[N];
    void add(int x,int k){for(;x<=n;x+=lowbit(x))c[x]+=k;}
    void update(int l,int r,int k){add(l,k);add(r+1,-k);}
    int ask(int x){int s=0;for(;x;x-=lowbit(x))s+=c[x];return s;}
}tra;
void init(int x,int fa){
    dep[x]=dep[fa]+1;
    dfn[x]=++idx;
    f[x][0]=fa;
    rep(i,1,20)f[x][i]=f[f[x][i-1]][i-1];
    for(int y:to[x]){
        if(y==fa)continue;
        init(y,x);
    }
    low[x]=idx;
}
int lca(int x,int y){
    if(x==y)return x;if(dep[x]<dep[y])swap(x,y);
    per(i,20,0)if(dep[f[x][i]]>=dep[y])x=f[x][i];
    if(x==y)return x;
    per(i,20,0)if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
    return f[x][0];
}
void calc(int l,int r,vector<int>v){
    if(l==r){for(int x:v)ans[x]=l;return;}
    int mid=(l+r)>>1;mid++;
    while(pos<mid){
        pos++;
        for(int x:gua[pos]){tra.update(dfn[x],low[x],hsh[pos]);}
    }
    while(pos>mid){
        for(int x:gua[pos]){tra.update(dfn[x],low[x],-hsh[pos]);}
        pos--;
    }
    vector<int>vl,vr;vl.clear();vr.clear();
    for(int x:v){
        int u1=ak[x].u1,u2=ak[x].u2,v1=ak[x].v1,v2=ak[x].v2;
        int la1=lca(u1,v1),la2=lca(u2,v2);
        if(tra.ask(dfn[u1])+tra.ask(dfn[v1])-tra.ask(dfn[la1])-tra.ask(dfn[f[la1][0]])!=
           tra.ask(dfn[u2])+tra.ask(dfn[v2])-tra.ask(dfn[la2])-tra.ask(dfn[f[la2][0]]))
           vl.push_back(x);
        else vr.push_back(x);
    }
    calc(l,mid-1,vl);
    calc(mid,r,vr);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n;rep(i,1,n-1){int u,v;cin>>u>>v;to[u].push_back(v);to[v].push_back(u);}
    rep(i,1,n)cin>>c[i];rep(i,1,n)gua[c[i]].push_back(i);rep(i,1,n)hsh[i]=rd();
    cin>>q;rep(i,1,q)cin>>ak[i].u1>>ak[i].v1>>ak[i].u2>>ak[i].v2;
    vector<int>v;v.clear();rep(i,1,q)v.push_back(i);
    init(1,0);calc(0,n,v);
    rep(i,1,q)cout<<ans[i]<<'\n';
    return 0;
}
```

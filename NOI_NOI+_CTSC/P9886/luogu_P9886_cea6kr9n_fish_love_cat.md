树启板子。

---

题意省流，给一个不一定连通的无向图，对每个边求删掉它以后所有连通块的众数出现次数之和。

那首先发现不连通没啥用，把其他连通块的贡献单独拉出去统计，于是只需要解决当前所在的这个连通块的贡献即可。

然后你发现非桥的边删除没有影响，考虑对着边双缩点建一个圆方树出来，于是现在就变成对每个边计算子树内众数出现次数以及子树外众数出现次数。

子树内的这个是平凡的，每个点维护一下子树点集，直接 dsu 拍上去没了，然后子树外的这个也是平凡的，从上到下 dfs 的时候带着一个全集下放下去，对每个儿子按照先轻后重的顺序把这个子树里的东西从全集中扔出去，然后如果是轻儿子就暴力恢复，否则就继承然后遍历其他轻儿子大力删除，于是就维护出了子树外的点集，莫队式维护一个桶维护众数就可以了。

复杂度用哈希表做到一只萝卜，用 `set` 就是两个萝卜。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
using namespace std;
int a[N];
vector<pair<int,int>>vee[N];
vector<pair<int,int>>ve[N];
vector<vector<int>>sc;
bool flg[N];
int ans[N];
bool vis[N];
int dfn[N],low[N],dfnn;
stack<int>s;
int fa[N];
unordered_map<int,int>mp[N];
int mpx[N];
int siz[N];
unordered_map<int,int>all;
unordered_map<int,int>t;
int mx;
int SUM;
int SUM_[N];
int root[N];
void dfsiz(int x,int fath){
    vis[x]=1;
    dfnn++;
    low[x]=dfn[x]=dfnn;
    s.push(x);
    for(auto i:vee[x])
    if(!vis[i.first]){
        dfsiz(i.first,i.second);
        low[x]=min(low[x],low[i.first]);
    }else if(i.second!=fath)low[x]=min(low[x],dfn[i.first]);
    if(low[x]==dfn[x]){
        vector<int>flc;
        while(1){
            int qwq=s.top();
            flc.push_back(qwq);
            s.pop();
            fa[qwq]=sc.size();
            if(qwq==x)break;
        }
        sc.push_back(flc);
    }
}
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
void dfsiz2(int x,int fa){
    siz[x]=sc[x].size();
    vis[x]=1;
    for(auto i:ve[x])
    if(i.first!=fa)
    dfsiz2(i.first,x),siz[x]+=siz[i.first];
}
void del(int x){
    t[all[x]]--;
    if(t[mx]==0)mx--;
    all[x]--;
    t[all[x]]++;
}
void ins(int x){
    t[all[x]]--;
    if(all[x]==mx)mx++;
    all[x]++;
    t[all[x]]++;
}
void clr(int x,int fa,bool op=0){
    for(int i:sc[x])
    if(op)del(a[i]);
    else ins(a[i]);
    for(auto i:ve[x])
    if(i.first!=fa)clr(i.first,x,op);
}
void merge(int x,int y){
    x=find(x);
    y=find(y);
    if(mp[x].size()<mp[y].size())swap(x,y);
    for(auto i:mp[y])
    mp[x][i.first]+=i.second,mpx[x]=max(mpx[x],mp[x][i.first]);
    mp[y].clear();
    fa[y]=x;
}
int twt;
void dfs(int x,int fa,int op,int rt){
    vis[x]=1;
    root[op]=rt;
    int mxx=-1,id=-1,oop=-1;
    for(int i:sc[x])
    mp[x][a[i]]++,mpx[x]=max(mpx[x],mp[x][a[i]]);
    for(auto i:ve[x])
    if(i.first!=fa&&mxx<siz[i.first])
    mxx=siz[i.first],id=i.first,oop=i.second;
    for(auto i:ve[x])
    if(i.first!=fa&&i.first!=id){
        dfs(i.first,x,i.second,rt);
        clr(i.first,x,0);
    }
    if(oop!=-1)
    dfs(id,x,oop,rt);
    for(auto i:ve[x])
    if(i.first!=fa&&i.first!=id)
    clr(i.first,x,1);
    for(auto i:ve[x])
    if(i.first!=fa)merge(x,i.first);
    for(int i:sc[x])del(a[i]);
    if(op==-1){
        SUM+=mpx[find(x)];
        SUM_[rt]=mpx[find(x)];
        return;
    }
    ans[op]=mx+mpx[find(x)];
}
void solve(){
    twt++;
    s=stack<int>();
    sc.clear();
    all.clear();
    t.clear();
    SUM=mx=0;
    int n,m;
    cin>>n>>m;
    t[0]=n;
    dfnn=0;
    for(int i=0;i<=max(n,m);i++)
    mpx[i]=ans[i]=vis[i]=flg[i]=0,ve[i].clear(),vee[i].clear(),mp[i].clear();
    for(int i=1;i<=n;i++)
    cin>>a[i];
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        if(u==v){
            flg[i]=1;
            continue;
        }
        vee[u].push_back({v,i});
        vee[v].push_back({u,i});
    }
    for(int i=1;i<=n;i++)
    if(!vis[i])dfsiz(i,-1);
    for(int i=1;i<=n;i++)
    for(auto j:vee[i])
    if(fa[j.first]==fa[i])flg[j.second]=1;
    else ve[fa[i]].push_back({fa[j.first],j.second});
    n=sc.size()-1;
    for(int i=0;i<=n;i++)
    fa[i]=i,vis[i]=0;
    for(int i=0;i<=n;i++)
    if(!vis[i])dfsiz2(i,-1);
    for(int i=0;i<=n;i++)
    vis[i]=0;
    for(int i=0;i<=n;i++)
    if(!vis[i]){
        clr(i,-1,0);
        dfs(i,-1,-1,i);
    }
    for(int i=1;i<=m;i++)
    if(flg[i])cout<<SUM<<' ';
    else cout<<ans[i]-SUM_[root[i]]+SUM<<' ';
    cout<<endl;
}
signed main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// 这…这样真的能找到追杀者吗

// 结果 要是被他看到这个场面
// 我们就束手无策了

// 如果我猜想的没错
// 他十有八九会露出破绽
// 成功找出人后 会立刻进入战斗
// 你就顺着逃跑的人群 离开这里

// 我也要…

// 结果…
// 你要是留下不走 会成为我的弱点
// 再被抓为人质的话 我会毫不犹豫地抛下你
// 我们居住的世界原本就不同
// 再也不会见到的人 就赶紧忘掉吧
```

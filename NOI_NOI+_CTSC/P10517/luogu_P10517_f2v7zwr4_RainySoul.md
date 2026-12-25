首先设包含所有关键点的最小连通子图中圆点个数为 $s$，那么可以知道答案就是 $n-s$。

于是我们现在考虑如何求这个圆点个数。

可以将一个圆点挂在连向他父亲方点的边上计数，那么现在变成统计子图中有多少条这样的边。

有一个子图内边数计数的经典 $\text{trick}$：将所有关键点按照 $\text{dfn}$ 序排序之后求 $\text{dfn}$ 序相邻的两点之间的 $dis$，然后对些个 $dis$ 求和得到的就是边数乘二。注意 $\text{dfn}$ 序最大和最小的两点之间也要算 $dis$，可以想到这样做将每条边恰好覆盖两遍。

于是使用 $\text{set}$ 维护当前的关键点点集的 $\text{dfn}$ 序，插入和删除影响的点都只有前一个和后一个，可以做到 $O(\log n)$ 的单次操作。

时间复杂度 $O(n+q\log n)$。

有一个特判要注意，我们将圆点挂在连向父亲的边上计数的方式可能会漏算，当所有关键点的 $\text{LCA}$ 是圆点的话这个圆点实际上没有被计算过，最后加上它就可以了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200010;

inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}

vector<int> e[N],T[N];
int dfn[N],low[N],cnt,tot;
int n,m,q;
stack<int> s;

void dfs(int now){
    dfn[now]=++cnt;
    low[now]=dfn[now];
    s.push(now);
    for(int i=0;i<(int)e[now].size();i++){
        int to=e[now][i];
        if(!dfn[to]){
            dfs(to);
            low[now]=min(low[now],low[to]);
            if(low[to]==dfn[now]){
                tot++;
                while(1){
                    int x=s.top();
                    T[tot].push_back(x);
                    T[x].push_back(tot);
                    s.pop();
                    if(x==to)break;
                }
                T[tot].push_back(now);
                T[now].push_back(tot);
            }
        }
        else{
            low[now]=min(low[now],dfn[to]);
        }
    }
}

int sz[N],fa[N],dep[N],son[N],top[N],DFN[N],back[N];

void dfs1(int now,int fz){
    sz[now]=1;
    fa[now]=fz;
    dep[now]=dep[fz]+1;
    for(int i=0;i<(int)T[now].size();i++){
        int to=T[now][i];
        if(to==fz)continue;
        dfs1(to,now);
        sz[now]+=sz[to];
        if(sz[to]>sz[son[now]])son[now]=to;
    }
}

int temp=0;

void dfs2(int now,int tp){
    top[now]=tp;
    if(!son[now]){
        DFN[now]=++temp;
        back[temp]=now;
        return;
    }
    dfs2(son[now],tp);
    for(int i=0;i<(int)T[now].size();i++){
        int to=T[now][i];
        if(to==fa[now]||to==son[now])continue;
        dfs2(to,to);
    }
    DFN[now]=++temp;
    back[temp]=now;
}

set<int> mp;

int LCA(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]])swap(x,y);
        x=fa[top[x]];
    }
    if(dep[y]>dep[x])return x;
    return y;
}

int getdis(int x,int y){
    int lca=LCA(x,y);
    return ceil((dep[x]-dep[lca])/2.0)+ceil((dep[y]-dep[lca])/2.0);
    //这里的ceil是因为如果lca为圆点那么我们要计数的边的数量为 dis/2
    //如果lca为方点我们要计数的边的数量为 dis/2+1
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read(),m=read(),q=read();
    tot=n;
    for(int i=1;i<=m;i++){
        int u=read(),v=read();
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs(1);dfs1(1,0);dfs2(1,1);
    int ans=0;
    while(q--){
        int x=read();
        auto it=mp.find(DFN[x]);
        if(it!=mp.end()){//找出是哪些然后删除贡献
            if(mp.size()==1){
                mp.erase(it);
            }
            else if(it==mp.begin()){
                int pre=*prev(mp.end());
                int nxt=*next(it);
                ans-=getdis(back[pre],x);
                ans-=getdis(back[nxt],x);
                ans+=getdis(back[pre],back[nxt]);
                mp.erase(it);
            }
            else if(it==prev(mp.end())){
                int pre=*prev(it);
                int nxt=*mp.begin();
                ans-=getdis(back[pre],x);
                ans-=getdis(back[nxt],x);
                ans+=getdis(back[pre],back[nxt]);
                mp.erase(it);
            }
            else{
                int nxt=*next(it);
                int pre=*prev(it);
                ans-=getdis(back[pre],x);
                ans-=getdis(back[nxt],x);
                ans+=getdis(back[pre],back[nxt]);
                mp.erase(it);
            }
            
        }
        else{//还不在里面，需要插入
            if(mp.empty()){}
            else if(DFN[x]<*mp.begin()){
                int nxt=(*mp.begin());
                int pre=(*prev(mp.end()));
                ans-=getdis(back[pre],back[nxt]);
                ans+=getdis(back[pre],x);
                ans+=getdis(back[nxt],x);
            }
            else if(DFN[x]>*prev(mp.end())){
                int nxt=(*mp.begin());
                int pre=(*prev(mp.end()));
                ans-=getdis(back[pre],back[nxt]);
                ans+=getdis(back[pre],x);
                ans+=getdis(back[nxt],x);
            }
            else{
                int nxt=(*mp.upper_bound(DFN[x]));
                int pre=(*prev(mp.upper_bound(DFN[x])));
                ans-=getdis(back[pre],back[nxt]);
                ans+=getdis(back[pre],x);
                ans+=getdis(back[nxt],x);
            }
            mp.insert(DFN[x]);
        }
        if(mp.empty()){
            cout<<n<<'\n';
            continue;
        }
        int temp=ans/2;
        int lca=LCA(back[*mp.begin()],back[*prev(mp.end())]);
        if(lca<=n)temp++;//关于LCA的特判
        cout<<n-temp<<'\n';
    }
    return 0;
}
```

跑得飞快啊，卡卡常可能可以抢个最优解。

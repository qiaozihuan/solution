记点 $u$ 的度数为 $\operatorname{deg}_u$。

注意到：对于点 $u$ 和不含 $u$ 的集合 $S$，$|S| \geqslant 3$，可以通过操作 $S$ 和 $S \cup \{u\}$ 使得 $u$ 与 $S$ 之间的连边状态取反。称这个操作为基本操作，$x = |S|$，一次基本操作的代价为 $|S|(|S|+1)$。

讨论 $\operatorname{deg}$ 对操作代价的影响：

- $\operatorname{deg} = 1$ 时，先用一次 $x = 3$ 基本操作让 $\operatorname{deg}$ 增加 $3$，然后对其邻域用一次 $x = 4$ 的基本操作可以让这个点与其它点之间没有边，代价为 $66$。
- $\operatorname{deg} = 2$ 时，同理让 $\operatorname{deg}$ 增加 $3$ 后对其邻域用一次 $x = 5$ 的基本操作，代价为 $86$。
- $\operatorname{deg} = 3, 4, 5$ 时，对其邻域用一次 $x = \operatorname{deg}$ 的基本操作，代价分别为 $25, 41, 56$。
- $\operatorname{deg} \geqslant 6$ 时，将其邻域划分为若干个大小为 $3$ 的集合并上一个大小 $4$ 或 $5$ 的集合，分别套用 $\operatorname{deg} = 3, 4, 5$ 的做法。
  - 例如 $\operatorname{deg} = 10$ 时，将邻域划分成大小为 $3, 3, 4$ 的集合，代价为 $91$。
  - 如果有多种划分方法，划为 $3, 5$ 比划为 $4, 4$ 优，例如 $\operatorname{deg} = 8$ 时，大小为 $3, 5$ 的集合代价为 $81$，而大小为 $4, 4$ 的集合代价为 $82$。

可以发现除 $\operatorname{deg} = 1, 2$ 以外，代价全都小于 $20 + \operatorname{deg} \cdot 10$。

所以可以用上述操作将图转化为 $\operatorname{deg} \leqslant 2$ 的图，设新图上有 $n$ 个有度数的点，需要在 $20n + 100$ 的代价（不算边的代价限制）内将图删空。

此时图只有两种形态：一个环或一条链。

- 对于一个环，可以每次操作一个角的三个点，用 $9(n-2)$ 的代价将其删空；
- 对于一条链，可以每次操作一端的三个点，用 $9(n-2)$ 的代价将其删到只剩一条边。

现在得到了一张只有很多个一条边的图，可以选定一个点，每次操作这个点和另一个一条边上的两点，用 $9(\frac n 2 - 1)$ 的代价使其变成一个菊花图。注意到此前所有操作都没有新增边，所以剩余的边的限制可以直接用，若干次基本操作将菊花删完即可。

从上面的分析中可以看出代价的限制很松，这个做法随便通过。

```cpp
#include<iostream>
#include<vector>
#include<set>

using namespace std;

int n,m;
set<int>st[100005];

vector<vector<int>>ans;
static inline void rm3(int u){
    auto it1=st[u].begin();
    auto it2=next(it1);
    auto it3=next(it2);
    ans.push_back({*it1,*it2,*it3});
    ans.push_back({u,*it1,*it2,*it3});
    st[*it1].erase(u);
    st[*it2].erase(u);
    st[*it3].erase(u);
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
}
static inline void rm4(int u){
    auto it1=st[u].begin();
    auto it2=next(it1);
    auto it3=next(it2);
    auto it4=next(it3);
    ans.push_back({*it1,*it2,*it3,*it4});
    ans.push_back({u,*it1,*it2,*it3,*it4});
    st[*it1].erase(u);
    st[*it2].erase(u);
    st[*it3].erase(u);
    st[*it4].erase(u);
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
}
static inline void rm5(int u){
    auto it1=st[u].begin();
    auto it2=next(it1);
    auto it3=next(it2);
    auto it4=next(it3);
    auto it5=next(it4);
    ans.push_back({*it1,*it2,*it3,*it4,*it5});
    ans.push_back({u,*it1,*it2,*it3,*it4,*it5});
    st[*it1].erase(u);
    st[*it2].erase(u);
    st[*it3].erase(u);
    st[*it4].erase(u);
    st[*it5].erase(u);
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
    st[u].erase(st[u].begin());
}

bool vis[100005];
vector<int>vec[100005];
vector<int>pos;

static inline void dfs(int u){
    pos.push_back(u);
    vis[u]=true;
    for(auto v:vec[u])
        if(!vis[v])
            dfs(v);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;++i){
        int u,v;
        cin>>u>>v;
        st[u].insert(v);
        st[v].insert(u);
    }
    for(int u=1;u<=n;++u){
        if(st[u].size()<=2)
            continue;
        if(st[u].size()==3)
            rm3(u);
        else if(st[u].size()==4)
            rm4(u);
        else if(st[u].size()==5)
            rm5(u);
        else{
            int c=(int)st[u].size()/3-1;
            int r=(int)st[u].size()-c*3;
            while(c--)
                rm3(u);
            if(r==3)
                rm3(u);
            else if(r==4)
                rm4(u);
            else if(r==5)
                rm5(u);
        }
    }
    for(int u=1;u<=n;++u)
        for(auto v:st[u])
            vec[u].push_back(v);
    vector<pair<int,int>>rem;
    for(int u=1;u<=n;++u){
        if(vis[u]||vec[u].size()!=1)
            continue;
        pos.clear();
        dfs(u);
        for(int i=2;i<(int)pos.size();++i)
            ans.push_back({pos[0],pos[i-1],pos[i]});
        rem.push_back({pos.front(),pos.back()});
    }
    for(int u=1;u<=n;++u){
        if(vis[u]||vec[u].size()!=2)
            continue;
        pos.clear();
        dfs(u);
        for(int i=2;i<(int)pos.size();++i)
            ans.push_back({pos[0],pos[i-1],pos[i]});
    }
    if(!rem.empty()){
        vector<int>nd={rem[0].second};
        for(int i=1;i<(int)rem.size();++i){
            int x=rem[i].first,y=rem[i].second;
            ans.push_back({rem[0].first,x,y});
            nd.push_back(x);
            nd.push_back(y);
        }
        int u=rem[0].first;
        for(int i=2;i<(int)nd.size();i+=3){
            ans.push_back({u,nd[i-2],nd[i-1],nd[i]});
            ans.push_back({nd[i-2],nd[i-1],nd[i]});
        }
        if(nd.size()%3==2){
            int x=nd[nd.size()-2],y=nd[nd.size()-1];
            vector<int>v;
            for(int i=1;i<=n&&v.size()<3;++i)
                if(i!=u&&i!=x&&i!=y)
                    v.push_back(i);
            ans.push_back({v[0],v[1],v[2]});
            ans.push_back({u,v[0],v[1],v[2]});
            ans.push_back({v[0],v[1],v[2],x,y});
            ans.push_back({u,v[0],v[1],v[2],x,y});
        }else if(nd.size()%3==1){
            int x=nd[nd.size()-1];
            vector<int>v;
            for(int i=1;i<=n&&v.size()<3;++i)
                if(i!=u&&i!=x)
                    v.push_back(i);
            ans.push_back({v[0],v[1],v[2]});
            ans.push_back({u,v[0],v[1],v[2]});
            ans.push_back({v[0],v[1],v[2],x});
            ans.push_back({u,v[0],v[1],v[2],x});
        }
    }
    cout<<ans.size()<<'\n';
    for(auto p:ans){
        cout<<p.size();
        for(auto x:p)
            cout<<' '<<x;
        cout<<'\n';
    }
    return 0;
}
```

附赠 checker。

```cpp
#include"testlib.h"
#include<algorithm>
#include<set>

#define int long long

using namespace std;

int n,m,q;
int a[100005];
set<int>st[100005];

signed main(signed argc,char*argv[]){
    registerTestlibCmd(argc,argv);
    n=inf.readInt(1,1e5);
    m=inf.readInt(1,1e5);
    for(int i=1;i<=m;++i){
        int u=inf.readInt(1,n);
        int v=inf.readInt(1,n);
        st[u].insert(v);
        st[v].insert(u);
    }
    int cost=0;
    int lim=20*n+10*m+100;
    q=ouf.readInt(0,lim);
    for(int t=1;t<=q;++t){
        int x=ouf.readInt(1,n);
        for(int i=1;i<=x;++i)
            a[i]=ouf.readInt(1,n);
        sort(a+1,a+x+1);
        for(int i=1;i<x;++i)
            if(a[i]==a[i+1])
                quitf(_wa,"Invalid construction: not a set (op %lld)",t);
        cost+=x*x;
        if(cost>lim)
            quitf(_wa,"Invalid construction: cost exceed (op %lld)",t);
        for(int i=1;i<=x;++i)
            for(int j=i+1;j<=x;++j){
                if(st[a[i]].count(a[j]))
                    st[a[i]].erase(a[j]);
                else
                    st[a[i]].insert(a[j]);
                if(st[a[j]].count(a[i]))
                    st[a[j]].erase(a[i]);
                else
                    st[a[j]].insert(a[i]);
            }
    }
    for(int i=1;i<=n;++i)
        if(!st[i].empty())
            quitf(_wa,"Invalid construction: not an empty graph");
    quitf(_ok,"cost = %lld",cost);
}
```

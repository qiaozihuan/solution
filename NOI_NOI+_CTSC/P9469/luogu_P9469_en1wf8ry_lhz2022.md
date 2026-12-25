注意到这题细节很多很多。

首先我们把原来的一些管道称为原树。原树理应是很多内向有根树组成的森林，所以每一个节点都最多有一个出边，如果有多个就已经不可能了。并且这里不存在环。我们称之为关键点。

然后我们考虑一下这些限制到底是什么，实际上我们发现，当且仅当从某一个关键点出发，同时禁止了连向某一森林所有元素的所有边，才算禁止。

题目启发了我们建立反向边，然后从一个关键点 $u$ 开始搜索，然后标记所有遇到的森林。被标记到的点说明从 $u$ 开始能遇到。注意到不一定能遇到所有森林，但是我们可以一直找没有被搜过的关键点。可以证明，最后一个被搜到的关键点就是根。

然后只需要从根出发遍历即可，即可完成构造。

然而你发现这个反图边数有点多，没有办法建出来。但是被禁止的边是及其有限的。但是我们可以直接遇到一个点，从小到大枚举还没有遇到的森林，然后判断是否被禁止连边。这个是一个均摊，复杂度是对的。

然后就做完了，代码不太好写，可以看一下后面的具体实现。

实际上这个解法虽然是 $O(n\log n)$ 的但是完全跑不过带根号的。

:::info[代码（最优解倒数第二页）]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 300007
#define int long long

int out[N];
vector<int> g[N],d[N];
int n,m,k;
vector<int> ban[N];
int bel[N];
int rt[N];
int sz[N];
map<pair<int,int>,int> mpp;// i~j,id
set<int> st[N]; // all bans
set<pair<int,int>> stt;
map<pair<int,int>,int> path;//i~j这条路上，连的是啥点，没有就是都ok
vector<int> bl[N];//kuai
set<int> bbb[N];


void dfs(int u,int bid){
    bl[bid].push_back(u);
    sz[bid]++;
    bel[u]=bid;
    for(auto v:d[u]){
        dfs(v,bid);
    }
}

int visr[N];
void pring(int u){
    visr[u]=1;
    for(auto v:d[u]){
        if(visr[v]){
            cout<<"NO\n";
            exit(0);
        }
        pring(v);
    }
}

int tree[N];

signed main(){
    cin>>n>>m>>k;
    for(int i=1;i<=m;++i){
        int u,v;
        cin>>u>>v;
        ++u,++v;
        g[u].push_back(v);
        d[v].push_back(u);
        if(++out[u]==2){
            cout<<"NO\n";
            return 0;
        }
    }
    for(int i=1;i<=k;++i){
        int c,d;
        cin>>c>>d;
        ++c,++d;
        ban[c].push_back(d);
        bbb[c].insert(d);
    }
    int bid=0;
    for(int i=1;i<=n;++i){
        if(out[i]==0){
            rt[++bid]=i;
            dfs(i,bid);
        }
    }
    for(int i=1;i<=n;++i){
        if(bel[i]==0){
            cout<<"NO\n";
            return 0;
        }
    }
    int tot0=0;
    for(int i=1;i<=bid;++i){
        int u=rt[i];
        for(auto v:ban[u]){
            auto bv=bel[v];
            if(!mpp[{u,bv}]){
                mpp[{u,bv}]=++tot0;
            }
            int pp=mpp[{u,bv}];
            st[pp].insert(v);
            if(st[pp].size()==sz[bv]){
                stt.insert({bv,i});
            }
        }
    }
    for(int i=1;i<=bid;++i){
        stt.insert({i,i});
    }
    set<int> nw;
    for(int i=1;i<=bid;++i){
        nw.insert(i);
    }
    vector<int> stk;
    int froot;
    while(nw.size()){
        auto uu=*nw.begin();
        nw.erase(nw.find(uu));
        stk.push_back(uu);
        froot=uu;
        while (!stk.empty()){
            auto u=stk.back();
            stk.pop_back();
            auto it=nw.begin();
            for(;it!=nw.end();){
                if(!stt.count({u,*it})){
                    stk.push_back(*it);
                    it=nw.erase(it);
                }
                else{
                    ++it;
                }
            }
        }
        
    }
    nw.clear();
    for(int i=1;i<=bid;++i){
        nw.insert(i);
    }
    nw.erase(froot);
    stk.clear();
    stk.push_back(froot);
    int tottt=1;
    while (!stk.empty()){
        auto u=stk.back();
        stk.pop_back();
        auto it=nw.begin();
        for(;it!=nw.end();){
            if(!stt.count({u,*it})){
                stk.push_back(*it);
                it=nw.erase(it);
                ++tottt;
            }
            else{
                ++it;
            }
        }
    }
    if(tottt<bid){
        cout<<"NO\n";
        return 0;
    }
    memset(tree,-1,sizeof(tree));
    nw.clear();
    for(int i=1;i<=bid;++i){
        nw.insert(i);
    }
    nw.erase(nw.find(froot));
    stk.clear();
    stk.push_back(froot);
    while (!stk.empty()){
        auto u=stk.back();
        stk.pop_back();
        auto it=nw.begin();
        for(;it!=nw.end();){    
            if(!stt.count({u,*it})){
                tree[*it]=u;
                stk.push_back(*it);
                it=nw.erase(it);
            }
            else{
                ++it;
            }
        }
    }
    for(int i=1;i<=bid;++i){
        if(i!=froot&&tree[i]==-1){
            cout<<"NO\n";
            return 0;
        }
    }
    vector<pair<int,int> > res;
    for(int i=1;i<=n;++i){
        for(auto v:g[i]){
            res.push_back({i-1,v-1});
        }
    }
    for(int i=1;i<=bid;++i){
        if(i==froot) continue;
        int fl=0;
        int u=tree[i],v=rt[i];
        for(auto vv:bl[u]){
            if(!bbb[v].count(vv)){
                res.push_back({rt[i]-1,vv-1});
                fl=1;
                break;
            }
        }
        if(!fl){
            cout<<"NO\n";
            return 0;
        }
    }
    if(res.size()!=n-1){
        cout<<"NO\n";
        return 0;
    }
    else{
        //cout<<"YES\n";
        for(auto u:res){
            cout<<u.first<<' '<<u.second<<'\n';
        }
    }
}
```
:::

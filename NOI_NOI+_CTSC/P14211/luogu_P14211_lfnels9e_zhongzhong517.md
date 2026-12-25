首先，这条公共的链有两种情况，一种是直链，一种带拐点。不难发现直链的情况两条路径的 lca 一定不同，带拐点的情况两条路径的 lca 一定相同。

然后分析直链的情况。枚举这条直链深度大的点，需要找出能到达的最上面的点。这相当于求一个两条起点在当前点子树内的路径，让两条路径的 lca 的深度最大值尽可能小。

所以需要对于每个点维护一个集合 $A$，记录一个端点在当前点子树内的所有路径的 lca，然后取深度次小的即可。可以使用树上启发式合并实现。

最后分析有拐点的情况。仍然枚举这条路径的一个端点，需要找到两条路径，满足 lca 相同，一个端点在当前点的子树内，且另一个端点浅的那条深度尽可能大。

有一个结论：lca 深度最大的点一定是候选点中 dfn 相邻的。所以可以对于每个点都开一个 set，维护每个点的 dfn，每插入一个点就看一下前驱后继，更新一下答案。至于怎么维护，仍然使用树上启发式合并。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, k, ans, idx, idy, tot, u[200005], v[200005], w[200005], sz[200005], son[200005], dfn[200005], rk[200005], top[200005], depth[200005], f[200005];
vector<pair<int, int> > upd1[200005];
vector<pair<pair<int, int>, int> > upd2[200005];
vector<int> g[200005];
void dfs1(int x, int fa){
    f[x] = fa;
    depth[x] = depth[fa] + 1;
    sz[x] = 1;
    for(int _ = 0; _ < g[x].size(); _++){
        int i = g[x][_];
        dfs1(i, x);
        sz[x] += sz[i];
        if(sz[i] > sz[son[x]]) son[x] = i;
    }
}
void dfs2(int x, int t){
    top[x] = t;
    dfn[x] = ++tot;
    rk[tot] = x;
    if(son[x]) dfs2(son[x], t);
    for(int _ = 0; _ < g[x].size(); _++){
        int i = g[x][_];
        if(i == f[x] || i == son[x]) continue;
        dfs2(i, i);
    }
}
inline int lca(int x, int y){
    while(top[x] != top[y]){
        if(depth[top[x]] < depth[top[y]]) swap(x, y);
        x = f[top[x]];
    }
    if(depth[x] < depth[y]) return x;
    return y;
}
inline int dis(int x, int y){
	return depth[x] + depth[y] - (depth[lca(x, y)] << 1);
}
struct node{
    int first, second;
    bool operator < (node a) const {
        if(a.first != first) return first < a.first;
        return second < a.second;
    }
};
set<node> st;//存储深度最小的两个点
set<pair<pair<int, int>, int> > st2[200005];
bitset<200005> vis;
void add(int x, int y){
    for(int _ = 0; _ < upd1[x].size(); _++){
        pair<int, int> i = upd1[x][_];
        st.insert({depth[i.first], i.second});
    }
    for(int _ = 0; _ <  upd2[x].size(); _++){
        pair<pair<int, int>, int> i = upd2[x][_];
        if(vis[i.second]) continue;
        vis[i.second] = 1;
        set<pair<pair<int, int>, int> >::iterator it = st2[i.first.first].insert({{dfn[i.first.second], i.first.second}, i.second}).first;
        set<pair<pair<int, int>, int> >::iterator itl = it, itr = it;
        if(it != st2[i.first.first].begin()){
            itl--;
            int lc = lca((*itl).first.second, i.first.second);
            int tmp = dis(lc, y);
            if(tmp > ans){
                ans = tmp;
                idx = i.second;
                idy = (*itl).second;
            }
        }
        itr++;
        if(itr != st2[i.first.first].end()){
            int lc = lca(i.first.second, (*itr).first.second);
            int tmp = dis(lc, y);
            if(tmp > ans){
                ans = tmp;
                idx = i.second;
                idy = (*itr).second;
            }
        }
    }
}
void del(int x){
    for(int _ = 0; _ < upd1[x].size(); _++){
        pair<int, int> i = upd1[x][_];
        st.erase({depth[i.first], i.second});
    }
    for(int _ = 0; _ < upd2[x].size(); _++){
        pair<pair<int, int>, int> i = upd2[x][_];
        st2[i.first.first].erase({{dfn[i.first.second], i.first.second}, i.second});
        vis[i.second] = 0;
    }
}
void dsu(int x, bool flag){
    for(int _ = 0; _ < g[x].size(); _++){
        int i = g[x][_];
        if(i == son[x]) continue;
        dsu(i, 1);
    }
    if(son[x]) dsu(son[x], 0);
    add(x, x);
    for(int _ = 0; _ < g[x].size(); _++){
        int i = g[x][_];
        if(i == son[x]) continue;
        for(int j = dfn[i]; j < dfn[i] + sz[i]; j++) add(rk[j], x);
    }
    if(st.size() >= 2){
        set<node>::iterator it = st.begin();
        it++;
        int tmp = depth[x] - it->first;
        if(tmp > ans){
            ans = tmp;
            idx = st.begin()->second;
            idy = it->second;
        }
    }
    if(flag){
        for(int i = dfn[x]; i < dfn[x] + sz[x]; i++) del(rk[i]);
    }
}
signed main(){
    cin.tie(0) -> sync_with_stdio(0);
	cin >> n >> k;
    int p;
    for(int i = 2; i <= n; i++){
        cin >> p;
        g[p].push_back(i);
    }
    dfs1(1, 0);
    dfs2(1, 1);
    for(int i = 1; i <= k; i++){
        cin >> u[i] >> v[i];
        w[i] = lca(u[i], v[i]);
        upd1[u[i]].push_back({w[i], i});
        upd1[v[i]].push_back({w[i], i});
        upd2[u[i]].push_back({{w[i], v[i]}, i});
        upd2[v[i]].push_back({{w[i], u[i]}, i});
    }
    dsu(1, 0);
    if(ans == 0){
    	cout << "0\n1 2";
    	return 0;
	}
    cout << ans << "\n" << idx << " " << idy;
	return 0;
}
```

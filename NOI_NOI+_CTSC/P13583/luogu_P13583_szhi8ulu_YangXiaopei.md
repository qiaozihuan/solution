## 题意：

给你一棵 $2n$ 个点的树，每个点有一个颜色。共有 $n$ 种颜色，每种颜色有 $2$ 个，求能否选出一个 $n$ 个点的连通块使每种颜色恰好一个。

## 题解：

首先我们可以想到，这个颜色限制条件相当于一对同色的点 $u, v$，选了 $u$ 就不能再选 $v$，选了 $v$ 就不能再选 $u$。

这个东西我们可以想到 2-SAT 这种算法。

于是考虑怎么解决连通块的限制。

发现我们选了一个点 $x$ 之后，没有办法说它的父亲或是儿子选还是不选，除非这个点的某个方向上已经有了点 $y$。那么我们就可以说 $(x, y)$ 路径上的点都要选。

通过这个思路，我们可以选择先钦定一个点必选，那么枚举其他点的时候那就是这条路径上的点都要选。

实现起来相当于钦定一个根节点必选，也就是选了 $i$，就必须要选 $fa_i$。

那么只要把限制条件全部存下来跑 2-SAT 就可以了。

最后无解也是选一个点的状态和不选一个点的状态在一个强连通分量里面。

统计答案可以对于每个颜色，选其两个点所在强连通分量编号较小的，就不会算重复了。

至于钦定的根节点，只要在最终的答案连通块里这份代码就是对的。

实现起来可以让颜色 $1$ 的两个点都跑一遍就行了。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define N 200005
#define int long long
using namespace std;
int T, n, x, y, id, cnt, flg, c[N];
int scc[N << 1], dfn[N << 1], low[N << 1], vis[N << 1];
vector<int> v[N], g[N], e[N << 1];
stack<int> st;
void tarjan(int cur){//2-SAT的缩点
    id++, st.push(cur);
    vis[cur] = 1, dfn[cur] = low[cur] = id;
    for(auto i : e[cur]){
        if(!dfn[i]){
            tarjan(i);
            low[cur] = min(low[cur], low[i]);
        }
        else if(vis[i]){
            low[cur] = min(low[cur], low[i]);
        }
    }
    if(low[cur] == dfn[cur]){
        cnt++;
        while(st.top() != cur){
            int t = st.top(); st.pop();
            vis[t] = 0, scc[t] = cnt;
        }
        st.pop();
        vis[cur] = 0, scc[cur] = cnt;
    }
}
int get(int cur){//cur点同色的对应点
    return g[c[cur]][0] + g[c[cur]][1] - cur;
}
void dfs(int cur, int fa){
    e[cur].push_back(get(cur) + 2 * n);//选cur则不选cur的同色点
    e[cur + 2 * n].push_back(get(cur));//不选cur则选cur的同色点
    if(fa){
        e[cur].push_back(fa);//选cur则选其父亲
        e[fa + 2 * n].push_back(cur + 2 * n); //不选其父亲则不选cur
    }
    for(auto i : v[cur]){
        if(i != fa){
            dfs(i, cur);
        }
    }
}
void work(int s){
    while(!st.empty()){
		st.pop();
	}
    for(int i = 1; i <= 4 * n; i++){
        e[i].clear();
        scc[i] = dfn[i] = low[i] = vis[i] = 0;
	}
    id = cnt = 0, dfs(s, 0);
    for(int i = 1; i <= 4 * n; i++){
        if(!dfn[i]){
			tarjan(i);
		}
    }
    for(int i = 1; i <= 2 * n; i++){
        if(scc[i] == scc[i + 2 * n]){//选i和不选i在一起，无解
			return;
		}
    }
    flg = 1;
    for(int i = 1; i <= n; i++){
        if(scc[g[i][0]] < scc[g[i][1]]){
            cout << g[i][0] << " ";
        }
        else{
            cout << g[i][1] << " ";
        }
    }
    cout << "\n";
    return;
}
void init(){
	id = cnt = flg = 0;
	for(int i = 1; i <= 2 * n; i++){
		g[i].clear(), v[i].clear();
	}
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> T;
    while(T--){
		cin >> n;
		for(int i = 1; i <= 2 * n; i++){
			cin >> c[i], g[c[i]].push_back(i);//把i存进c[i]颜色的桶里
		}
		for(int i = 1; i < 2 * n; i++){
			cin >> x >> y;
			v[x].push_back(y), v[y].push_back(x);
		}
		flg = 0;
		work(g[1][0]);//跑1颜色的第一个点
		if(!flg){
			work(g[1][1]);//上次无解，这次跑1颜色的第二个点
		}
		if(!flg){//两次无解，总体也无解
			cout << -1 << "\n";
		}
		init();
    }
    return 0;
}

```
::::

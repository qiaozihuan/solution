看到最多让交互库输出 $40000$，$n\le 5000$，就能很快想到用树上启发式合并。

先问一遍深度（直接对于 $2\le i\le n$，输出 `? 1 i`），然后将存每个节点的子树（节点 $1$ 的子树为 $1\sim n$）。对于每个节点，假设已知重儿子，就可以直接扫所有轻儿子，搜索子树。重儿子的子树自然也就知道了。

对于如何求重儿子，由于重儿子子树最大，所以随便在当前子树中随机一个点，若当前儿子是这个节点的祖先，就直接钦定其为重儿子。效率也是非常的高。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, sz[5005], son[5005], subtree[5005][5005], depth[5005], fa[5005];
set<int> st;
void dfs(int x){
	if(sz[x] == 1) return;
    st.clear();
	for(int i = 1; i < sz[x]; i++) st.insert(subtree[x][i]);
	st.erase(x);
	random_shuffle(subtree[x] + 1, subtree[x] + sz[x]);
	int tmp = subtree[x][rand() % (sz[x] - 1) + 1];
	for(int i = 1; i < sz[x]; i++){
		if(depth[subtree[x][i]] != depth[x] + 1) continue;
		fa[subtree[x][i]] = x;
	}
	for(int i = 1; i < sz[x]; i++){
		if(depth[subtree[x][i]] != depth[x] + 1) continue;
		int dis;
		if(subtree[x][i] == tmp) dis = 0;
		else{
			cout << "? 1 " << tmp << " " << subtree[x][i] << "\n" << flush;
			cin >> dis;
		}
		if(dis == abs(depth[tmp] - depth[subtree[x][i]])){
			son[x] = subtree[x][i];
			break;
		}//找重儿子 
	for(int i = 1; i < sz[x]; i++){
		if(depth[subtree[x][i]] != depth[x] + 1) continue;
		if(subtree[x][i] == son[x]) continue;
		cout << "? 2 " << subtree[x][i] << "\n" << flush;
		cin >> sz[subtree[x][i]];
		int cnt = 0;
		for(int j = 1; j <= sz[subtree[x][i]]; j++){
			int asdf;
			cin >> asdf;
			st.erase(asdf);
			if(asdf == subtree[x][i]) continue;
			subtree[subtree[x][i]][++cnt] = asdf;
		}
	}
	st.erase(son[x]);
	sz[son[x]] = st.size() + 1;
	int cnt = 0;
	for(auto i : st){
		if(i == son[x]) continue;
		subtree[son[x]][++cnt] = i;
	}
	for(int i = 1; i < sz[x]; i++){
		if(depth[subtree[x][i]] != depth[x] + 1) continue;
		dfs(subtree[x][i]);
	} 
}
int main(){
    srand(time(0));
    cin.tie(0) -> sync_with_stdio(0);
	cin >> n;
	for(int i = 2; i <= n; i++){
		cout << "? 1 1 " << i << "\n" << flush;
		cin >> depth[i];
	}
	sz[1] = n;
	for(int i = 1; i < n; i++) subtree[1][i] = i + 1;
	dfs(1);
	cout << "! ";
	for(int i = 2; i <= n; i++) cout << fa[i] << " ";
	cout << flush;
	return 0;
}
```

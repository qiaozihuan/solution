显然的最小割题目。

# 题解
先不考虑连带关系。那么将属于源点 $s$ 的点当作升级的点，属于汇点 $t$ 的点当作不升级的点，那么此题就变成了一个最小割问题。

考虑如何建边，将答案拆成所有收益减去损失或减少的收益。  
若某个点升级的得分 $x$ 是正数，那么就向 $s$ 连一条边权为 $x$ 的边，代表割掉这条边，即不升级这个点会损失 $x$ 的收益。  
反之，若某个点升级的得分 $x$ 是负数，那么就向 $t$ 连一条边权为 $-x$ 的边，代表割掉这条边，即升级这个点会损失 $-x$ 的收益。

接下来加入连带关系，可以把他们拆成两个点的关系，即 升级了 $i$ 就必须再升级 $j$，这时候要怎么做？  
这里有一个技巧，向 $i$ 到 $j$ 连一条容量足够大的边。那么只要 $i$ 升级了而 $j$ 没有升级，就会存在通路 $s \rightarrow i \rightarrow j \rightarrow t$。由于 $i$ 到 $j$ 的边权足够大，不会断 $i$ 到 $j$ 这条边，那么只能断 $s \rightarrow i$ 或 $j \rightarrow t$ 这条边，即改变方案，让这两个点要么都升级，要么都不升级。

# 代码

注意清空。
::::info[满分代码]
```cpp line-numbers
#include <bits/stdc++.h>
#define pub push_back
using namespace std;
const int N = 505, inf = 1e9;
int T, n, dep[N], cur[N], s, t;
vector <int> tp;
struct node{int x, y, r, s;} a[N];
double qjl(int x, int y, int xx, int yy){return sqrt((xx - x) * (xx - x) + (yy - y) * (yy - y));}
struct Node{int to, w, fx;};
vector <Node> ed[N];
void add(int u, int v, int w){
	int tmp = ed[v].size(), tmp2 = ed[u].size();
	ed[u].pub({v, w, tmp}), ed[v].pub({u, 0, tmp2});
}
queue <int> q;
bool bfs(){
	while(!q.empty()) q.pop();
	memset(dep, 0, sizeof dep);
	q.push(s), dep[s] = 1;
	while(!q.empty()){
		int tmp = q.front();
		q.pop();
		for(auto bl : ed[tmp]){
			int i = bl.to, bw = bl.w;
			if(bw && dep[i] == 0){
				dep[i] = dep[tmp] + 1, q.push(i);
				if(i == t) return 1;
			}
		}
	}
	return 0;
}
int dfs(int x, int dl){
	if(x == t || !dl) return dl;
	int sum = 0, js = 0;
	for(auto &bl : ed[x]){
		if(++js < cur[x]) continue;
		cur[x] = js;
		int i = bl.to, bw = bl.w;
		if(bw && dep[i] == dep[x] + 1){
			int hl = dfs(i, min(dl, bw));
			bl.w -= hl, ed[i][bl.fx].w += hl;
			sum += hl, dl -= hl;
			if(dl == 0) break;
		}
	}
	if(sum == 0) dep[x] = 0;
	return sum;
}
int qzdl(){
	int ans = 0, tmp = 0;
	while(bfs()){
		memset(cur, 0, sizeof cur);
		while((tmp = dfs(s, inf))) ans += tmp;
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> T;
	for(int tt = 1;tt <= T;tt++){
		cin >> n, s = n + 1, t = n + 2;
		int sum = 0;
		for(int i = 1;i <= n;i++){
			cin >> a[i].x >> a[i].y >> a[i].r >> a[i].s;
			if(a[i].s > 0) add(s, i, a[i].s), sum += a[i].s;
			else add(i, t, -a[i].s);
		}
		for(int i = 1;i <= n;i++){
			for(int j = 1;j <= n;j++){
				if(i != j && qjl(a[i].x, a[i].y, a[j].x, a[j].y) <= a[i].r) add(i, j, inf);
			}
		}
		cout << "Case #" << tt << ": " << sum - qzdl() << "\n";
		for(int i = 1;i <= n + 2;i++) ed[i].clear();
	}
	return 0;
}
```
::::

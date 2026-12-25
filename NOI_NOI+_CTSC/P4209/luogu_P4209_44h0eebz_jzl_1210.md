先看题目要求什么，首先要保证参与学生尽量多，然后再保证最少要多少钱，不难想到费用流模型。

# 题解
对于学生 $i$ 最多参加 $k$ 个小组，那么就从源点向 $i$ 连一条容量为 $k$，费用为 $0$ 的边，这样初始给每个学生的流就只有 $k$，也就保证了这个条件。  
每个学生如果要参加小组 $j$，则要交 $f_j$ 的手续费，那么我们要最小化财务支出，学生交费用反而让支出变少了，所以连的是 $i \rightarrow j$，容量为 $1$，费用为 $-f_j$ 的边。  
现在要注意一个问题，题目说到是最大化参与学生数，而不是学习小组总人数，也就是说，每个学生不一定要参加 $k$ 个小组，但至少要参加 $1$ 个，所以对于学生 $i$，连一条 $i \rightarrow t$，边权为 $k-1$，费用为 $0$ 的边，表示通过引流来让学生自由选择参与的小组数量。

然后最难的问题是奖励的钱该怎么处理，这个我一开始也没有想到，因为有平方的问题，所以我们要一个一个学生处理。  
考虑新增一个学生，要增加多少费用。如果新加了学生后这个小组 $i$ 后有 $x$ 个学生，通过计算，财务处要多付 $c_i \times (x^2-(x-1)^2)$ 的费用，所以从 $i$ 向 $t$ 连 $n$ 条边，每一条边表示新来一个学生要付的费用。那么费用流会按照加边顺序依次累加费用，也就完成了这个过程。

这题就结束了。

# 代码
当前最优解。
::::info[满分代码]
```cpp line-numbers
#include <bits/stdc++.h>
#define pub push_back
using namespace std;
const int N = 205, inf = 1e9;
int n, m, k, s, t, dis[N], cur[N], ans2, a[105][95], f[95];
bool vis[N];
struct Node{int to, w, c, fx;};
vector <Node> ed[N];
void add(int u, int v, int w, int c){
	int tmp = ed[v].size(), tmp2 = ed[u].size();
	ed[u].pub({v, w, c, tmp}), ed[v].pub({u, 0, -c, tmp2});
}
queue <int> q;
bool spfa(){
	for(int i = 1;i <= t;i++) dis[i] = inf;
	q.push(s), dis[s] = 0, vis[s] = 1;
	while(!q.empty()){
		int tmp = q.front();
		q.pop(), vis[tmp] = 0;
		for(auto bl : ed[tmp]){
			int i = bl.to, bw = bl.w, fy = bl.c;
			if(bw && dis[tmp] + fy < dis[i]){
				dis[i] = dis[tmp] + fy;
				if(!vis[i]) q.push(i), vis[i] = 1;
			}
		}
	}
	return dis[t] != inf;
}
int dfs(int x, int dl){
	if(x == t || !dl) return dl;
	int sum = 0, js = 0;
	vis[x] = 1;
	for(auto &bl : ed[x]){
		if(++js < cur[x]) continue;
		cur[x] = js;
		int i = bl.to, bw = bl.w, fy = bl.c;
		if(bw && dis[i] == dis[x] + fy && !vis[i]){
			int hl = dfs(i, min(dl, bw));
			bl.w -= hl, ed[i][bl.fx].w += hl;
			sum += hl, dl -= hl, ans2 += hl * fy;
			if(dl == 0) break;
		}
	}
	if(sum == 0) dis[x] = inf;
	vis[x] = 0;
	return sum;
}
int qzdl(){
	int ans = 0, tmp;
	while(spfa()){
		memset(cur, 0, sizeof cur);
		while((tmp = dfs(s, inf))) ans += tmp;
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> m >> k, s = n + m + 1, t = n + m + 2;
	for(int i = 1;i <= m;i++){
		int x;
		cin >> x;
		for(int j = 1;j <= n;j++) add(i + n, t, 1, x * (j * j - (j - 1) * (j - 1)));
	}
	for(int i = 1;i <= m;i++) cin >> f[i];
	for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++){
			char ch;
			cin >> ch;
			if(ch == '1') add(i, j + n, 1, -f[j]);
		}
	for(int i = 1;i <= n;i++) add(s, i, k, 0), add(i, t, k - 1, 0);
	int ans = qzdl();
	cout << ans2;
	return 0;
}
```
::::

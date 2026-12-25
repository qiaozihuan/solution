这道题目代码十分好写，但是思路不好想。  
当时想到最小路径覆盖就没有再继续往下想了。  
# 题解
这道题目先要明确几个点：
1.   首先就是要经过每个格子一次，然后回到自己的家。
2.   其次是让飞行次数最小。
3.   最后让消耗体力最小。

不难发现，如果只有两个条件就可以用费用流了。那么现在的办法就是合并其中的两个条件为一个。这是第一个难点（也许对于某些巨佬来说这一步都是一眼的）。  
容易发现对于第二个条件，转化过来就是尽量用跳跃，根据跳跃的方法想一下就能发现，只要能往下走就走直到实在走不了时才要用飞行。那么其实从某个位置一直跳到结尾这就形成了一条链，而飞行次数就是路径条数，那么对于这个条件就是一个最小路径覆盖问题。

现在再考虑第一个条件，不难发现只要从一条链顶端开始走走到结尾后再飞到其他链的顶端，这样就完成不重不漏，且每个点只走一次。  
可能有人会问：那么从起点开始走不就不符合从链顶端开始走的规矩了吗？其实这种情况从中间开始走，然后走过最后一条链再飞到起点所属这条链的顶端，在一路往下走就可以解决这个问题，答案同样是最小路径覆盖。也就是说，飞行次数与起点没关系，题目让输入那两个数就是多余来迷惑我们想到其他方法去的。

现在第一二条件被合成了一个：最小路径覆盖。剩下的这个就要看思考和转化能力。  
设 $i$ 行 $j$ 列的点为 $u$，$x$ 行 $y$ 列的点为 $v$。对于每一条边 $u \rightarrow v$，只要将费用设为 $h_{i,j} - h_{x,y}$ 就行了。推算过后发现一条链上经过漫长抵消过后，这条链的费用就是开头减去结尾，所有链的费用之和就是符合条件三要求的东西了。

# 代码
当前最优解。
::::success[点击展开]
```cpp line-numers
#include <bits/stdc++.h>
#define ll long long
#define pub push_back
using namespace std;
const int N = 5005, inf = 1e9;
int n, m, qx, qy, cur[N], dis[N], s, t, ans2, a[55][55], fx[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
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
	dis[s] = 0, q.push(s), vis[s] = 1;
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
		ans += dfs(s, inf);
	}
	return ans;
}
int d(int x, int y){return (x - 1) * m + y;}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin >> n >> m >> qx >> qy, s = 2 * n * m + 1, t = 2 * n * m + 2;
    for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++){
			cin >> a[i][j];
			add(s, d(i, j), 1, 0), add(d(i, j) + n * m, t, 1, 0);
		}
	for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++)
			for(int k = 0;k < 4;k++){
				int dx = i + fx[k][0], dy = j + fx[k][1];
				if(dx >= 1 && dx <= n && dy >= 1 && dy <= m && a[dx][dy] < a[i][j]){
					add(d(i, j), d(dx, dy) + n * m, 1, a[i][j] - a[dx][dy]);
				}
			}
	int ans = qzdl();
	cout << n * m - ans << " " << ans2; 
	return 0;
}
```
::::
# 后记
Upd on 2026.4.28：修改了原来的错误代码。

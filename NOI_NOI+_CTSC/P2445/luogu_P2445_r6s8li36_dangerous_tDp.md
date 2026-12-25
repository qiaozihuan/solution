远古老唐题，但是在模拟赛中认为自己的做法狗屁不通而放弃尝试（然而赛后改几下就过了），急需写题解泄愤。

看到这个极小的数据范围，显然能够支持我们的乱搞，所以我一开始的思路是使用 dfs 将每次观测时的现象倒推得到每个动物可能所在的笼子，然后二分图匹配乱搞一下就完了。但是赛后发现假了一坨。

首先 dfs 是深度优先，再结合我们设置的搜索标记将会导致无法直接找到最短距离（即会因算法的“绕路”使得无法找全可能笼子位置），因此需要使用 bfs。

其次是没必要对于每次观测都搜一遍，因为数据保证有解，所以对于每个动物只需要找它最早的出现时间和地点开始搜即可，这样做有助于帮助我们毫不显著地减小代码的运行成本。

细节方面注意动物不能走斜线，且输入的速度实际上是它的最大速度（或者看成它可以前进一段回退一段）。

so the code：

```cpp
#include <bits/stdc++.h>
#define pii pair<int, pair<int, int> >
#define ff first
#define ss second
using namespace std;
const int N = 110;
int n, p, r, id, a, b, t, d, v[N], bel[N], vis[N], ra[N][N];
//v：速度  vis：二分图匹配标记数组  bel：存点的匹配情况  ra：bfs 的标记数组
char c[N][N];//存地图 
bool an[N][N][N];//第 i 只动物是否可能初始在 (j, k)
pair<int, int> in[N], ans[N];//笼子编号对应坐标和答案
pii s[N];//每只动物第一次出现时间
vector<int> o[N][N], e[N];//笼子坐标对应编号和二分图邻接表
int dx[] = {0, 0, 1, 0, -1};
int dy[] = {0, -1, 0, 1, 0};
void bfs(int sp, int x, int y, int k){
	queue<pii> q;
	q.push({0, {x, y}});
	while (q.size()){
		pii now = q.front();q.pop();
		if (ra[now.ss.ff][now.ss.ss] == id || now.ff > k)continue;
		ra[now.ss.ff][now.ss.ss] = id, an[sp][now.ss.ff][now.ss.ss] = 1;
		for (int i = 1; i <= 4; i ++){
			int nx = now.ss.ff + dx[i], ny = now.ss.ss + dy[i];
			if (nx && ny && nx <= n && ny <= n && ra[nx][ny] != id && c[nx][ny] != '*')
				q.push({now.ff + 1, {nx, ny}});
		}
	}
}
bool dfs(int u){//匈牙利算法
	for (auto i : e[u]){
		if (vis[i] == id)continue;
		vis[i] = id;
		if (!bel[i] || dfs(bel[i]))
			return ans[u] = in[i], bel[i] = u;
	}
	return 0;
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= n; j ++)cin >> c[i][j];
	cin >> p;
	for (int i = 1; i <= p; i ++)
		cin >> a >> b, in[i] = {a, b}, o[a][b].push_back(i);//存笼子信息
	for (int i = 1; i <= p; i ++)cin >> v[i];
	cin >> r;
	for (int i = 1; i <= r && cin >> t >> a >> b >> d; i ++)//找最早时间
		s[d] = !s[d].ff || s[d].ff > t ? pii{t, {a, b}} : s[d];
	for (int i = 1; i <= p; i ++)
		if (s[i].ff)//对于被观测到的动物进行搜索
			++ id, bfs(i, s[i].ss.ff, s[i].ss.ss, s[i].first * v[i]);
	for (int i = 1; i <= p; i ++)
		for (int j = 1; j <= n; j ++)
			for (int k = 1; k <= n; k ++)
				if (an[i][j][k] || !s[i].ff)//要么被观测到且可到达，要么未被观测到去哪都行
					for (auto u : o[j][k])e[i].push_back(u);//坐标对应的笼子
	id = 0;
	for (int i = 1; i <= p; i ++)++ id, dfs(i);//二分图匹配
	for (int i = 1; i <= p; i ++)
		cout << i << " " << ans[i].ff << " " << ans[i].ss << '\n';
	return 0;
}
```

~~据此代码，建议降绿。~~

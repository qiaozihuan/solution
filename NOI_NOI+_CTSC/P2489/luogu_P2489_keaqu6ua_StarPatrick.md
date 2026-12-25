写一篇记忆化搜索的题解。

发现数据范围很小，于是大胆设计状态。

记录 $(x,y)$ 表示当前所在位置，$u$ 表示当前已知字母的状态，这里使用的是三进制，某一位为 0 表示这个字母还未知，为 1 表示这个字母已知无害，为 2 表示已知这个字母有害，再记录一个生命值 $rest$ 就可以了。

定义好状态后，考虑如何转移，这个直接在记忆化搜索里面直接再跑一个 dfs 或者 bfs，转移到终点或者未确定的字母处，可以发现这样转移是没有后效性的。

时间复杂度 $O(n^2m^23^kH)$。

虽然复杂度看起来很大，但是很多状态是搜不到的，最后跑得非常快（这个题数据也水，不加记忆化都差点过了，实现得好的搜索剪枝应该随便过）。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const double eps = 1e-5;
int n, m, s, H, sum, pw[10] = {1, 3, 9, 27, 81, 243}, dir[4][2] = {{1, 0}, {0, 1}, {-1, 0}, {0, -1}};
char a[35][35];
double dp[35][35][250][10], d[50], temp[250];
bool book[35][35][250][10];
double dfs(int x, int y, int u, int rest);
struct e{
	int x, y, u;
};
double dfs(int x, int y, int u, int rest) {
	if (!rest) return 0;
	if (temp[u]<eps) return 0;
	if (book[x][y][u][rest]) return dp[x][y][u][rest];
	book[x][y][u][rest] = 1;
	bool vis[35][35] = {};
	deque<e> q;
	q.push_front({x, y, 0});
	vis[x][y] = 1;
	double ans = 0;
	while (!q.empty()) {
		e t = q.front();
		q.pop_front();
		if (t.u>=rest) break;
		if (a[t.x][t.y]=='#') continue;
		if (a[t.x][t.y]=='@') return dp[x][y][u][rest]=1;
		if (a[t.x][t.y]!='.'&&u/pw[a[t.x][t.y]-'A']%3==0) {
			ans = max(ans, temp[u+pw[a[t.x][t.y]-'A']]/temp[u]*dfs(t.x, t.y, u+pw[a[t.x][t.y]-'A'], rest-t.u)+temp[u+2*pw[a[t.x][t.y]-'A']]/temp[u]*dfs(t.x, t.y, u+2*pw[a[t.x][t.y]-'A'], rest-t.u-1));
			continue;
		}
		for (int p=0;p<4;p++) {
			int dx = t.x+dir[p][0], dy = t.y+dir[p][1];
			if (!vis[dx][dy]&&dx>=1&&dx<=n&&dy>=1&&dy<=m) {
				vis[dx][dy] = 1;
				if (a[dx][dy]>='A'&&a[dx][dy]<='Z') {
					if (u/pw[a[dx][dy]-'A']%3==2) q.push_back({dx, dy, t.u+1});
					else q.push_front({dx, dy, t.u});
				}
				else q.push_front({dx, dy, t.u});
			}
		}
	}
	return dp[x][y][u][rest]=ans;
}
int main() {
	scanf("%d %d %d %d", &n, &m, &s, &H);
	int sx, sy;
	for (int p=1;p<=n;p++) {
		for (int k=1;k<=m;k++) {
			cin>>a[p][k];
			if (a[p][k]=='$') {
				sx = p;
				sy = k;
				a[p][k] = '.';
			}
		}
	}
	for (int p=0;p<(1<<s);p++) {
		scanf("%lf", &d[p]);
		sum+=d[p];
	}
	for (int p=0;p<(1<<s);p++) {
		d[p]/=sum;
	}
	for (int u=0;u<pw[s];u++) {
		for (int i=0;i<pw[s];i++) {
			bool flag = 0;
			int o = 0;
			for (int p=0;p<s;p++) {
				if (i/pw[p]%3==0) {
					flag = 1;
					break;
				}
				if (u/pw[p]%3&&i/pw[p]%3!=u/pw[p]%3) {
					flag = 1;
					break;
				}
				o+=(i/pw[p]%3-1)<<p;
			}
			if (!flag) temp[u]+=d[o];
		}
	}
	printf("%.3f", dfs(sx, sy, 0, H));
	return 0;
} 
```

恶臭细节题。

这道题看上去完全不可做，定睛一看 $K = 5$ 怎么做都能过了。很容易想到对于每个点每个时刻状态 $(x, y, dir)$（其中 $(x, y)$ 为坐标，$dir$ 为方向）一共只有 $O(nm)$ 种，非常少。所以可以以每个点为起点往外面直接找到它的行走状态路径，显然先是一条链后面进入了后面一个环。

对于它到点 $(ex, ey)$ 的状态，因为 $dir$ 不同所以有 $O(4^k)$ 种。如果 $k$ 个状态存在一个在链上，那么最小时刻就是这个在链上的时刻，从而可以直接判断。否则就是全在环上的情况。我们令这个状态在行走中是第 $t$ 步，环大小为 $m$，那么问题变成了求解一个最小 $c$ 使得 $c = t_i+k_im_i, \forall i\in[1, n]$。$k$ 特别讨厌，所以我们构造成线性同余方程组的形式吞掉 $k$。最后问题变成了 $c\equiv t_i \pmod {m_i}, \forall i \in [1, n]$，这就是 exCRT 的模板了。套一下即可。

代码细节很恶臭，调了很久。如果大家有细节错误可以到[这里](https://hsin.hr/coci/archive/2012_2013/)下载数据 qwq。

```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
using namespace std;
int cdiv(int n, int m) {
	return ((n % m == 0) ? (n / m) : (n / m + 1));
}
const ll inf = 9e18;
const int N = 50;
const int dx[4] = {0, 1, 0, -1};
const int dy[4] = {1, 0, -1, 0};
struct node {
	int x, y, dir;
};
int a[6][N + 10][N + 10];
int n, m, qk, X[N + 10], Y[N + 10], S[N + 10], edx, edy;

bool vis[N + 10][N + 10][5];
int step[6][N + 10][N + 10][5];

vector <node> vec[10];
int start[10], tim[10], c[10][10];//type[i] i->repeat
void getpath(int x, int y, int w, int ind) {
	int nowx = x, nowy = y, nowd = w, st = 0;
	while(1) {
		vis[nowx][nowy][nowd] = 1;
		step[ind][nowx][nowy][nowd] = st; st++;
		vec[ind].push_back((node){nowx, nowy, nowd});
		if(nowx == edx && nowy == edy) 
			c[ind][nowd] = st - 1;
		nowd = (nowd + a[ind][nowx][nowy]) % 4;

		int xx = nowx + dx[nowd], yy = nowy + dy[nowd];
		if(!(xx >= 1 && xx <= n && yy >= 1 && yy <= m)) {
			if(nowd == 0) nowd = 2;
			else if(nowd == 2) nowd = 0;
			else if(nowd == 1) nowd = 3;
			else if(nowd == 3) nowd = 1;
			xx = nowx + dx[nowd], yy = nowy + dy[nowd];
		}

		if(vis[xx][yy][nowd]) {
			start[ind] = step[ind][xx][yy][nowd];
			tim[ind] = vec[ind].size() - start[ind];
			break;
		}
		else {
			nowx = nowx + dx[nowd];
			nowy = nowy + dy[nowd];
		}
	}

	for(int i = 0; i < vec[ind].size(); i++)
		vis[vec[ind][i].x][vec[ind][i].y][vec[ind][i].dir] = 0;
}

int arrd[10];
ll ans = 9e18;
namespace excrt {
	int exgcd(int a, int b, int &x, int &y) {
		if(!b) {
			x = 1, y = 0;
			return a;
		}
		int d = exgcd(b, a % b, x, y);
		int tmp = x; x = y;
		y = tmp - a / b * y;
		return d;
	}
	int qmul(int n, int m, int Mod) {
		int res = 0;
		while(m) {
			if(m & 1) res = (res + n) % Mod;
			n = (n + n) % Mod, m >>= 1;
		}
		return res;
	}

	int d;
	int xxtyfc(int a, int b, int c) {
		int x, y;
		d = exgcd(a, c, x, y);
		if(b % d != 0) return -1;
		x = qmul(x, b / d, c);
		y = qmul(y, b / d, c);
		
		return (x % (c / d) + (c / d)) % (c / d);
	}
	int r[N + 10], m[N + 10];
	int excrt() {
		int x = xxtyfc(1, r[1], m[1]);
		int L = m[1];
		
		int maxn = 0;
		for(int i = 1; i <= qk; i++)
			maxn = max(maxn, r[i]);
		for(int i = 2; i <= qk; i++) {
			int t = xxtyfc(L, ((r[i] - x + m[i]) % m[i] + m[i]) % m[i], m[i]);
			if(t == -1) {
				return inf;
			}
			int tmp = L; 
			L = L / d * m[i];
			x = (x + qmul(t, tmp, L)) % L;
		}
		x %= L;//特别的 x 要比所有的 t 大！
		while(x < maxn)
			x += L;
		return x;
	}
}
void calc(int u) {//搜索
	if(u > qk) {
		int cnt = 0;
		for(int i = 1; i <= qk; i++)
			if(c[i][arrd[i]] == -1) return ;

		for(int i = 1; i <= qk; i++)
			if(c[i][arrd[i]] < start[i])
				cnt++;
		if(cnt) {//存在链上可以直接判断
			ll stand = -1;
			bool nos = 0;
			for(int i = 1; i <= qk; i++)//在链上的讨论
				if(c[i][arrd[i]] < start[i]) {
					if(stand < 0) stand = c[i][arrd[i]];
					else if(c[i][arrd[i]] != stand) {
						nos = 1;
						break;
					}
				}
			for(int i = 1; i <= qk; i++)//在环上的讨论
				if(c[i][arrd[i]] >= start[i]) {
					if(c[i][arrd[i]] > stand) {
						nos = 1;
						break;
					}
					else if((stand - c[i][arrd[i]]) % tim[i] != 0) {
						nos = 1;
						break;
					}
				}
			if(!nos) ans = min(ans, stand);
		}
		else {
			for(int i = 1; i <= qk; i++)
				excrt::r[i] = c[i][arrd[i]], excrt::m[i] = tim[i];//否则可以直接 excrt
			ans = min(ans, excrt::excrt());
		}

		return ;
	}
	for(int i = 0; i < 4; i++)
		if(c[u][i] != -1)
		arrd[u] = i, calc(u + 1);
}
signed main() {
	memset(c, -1, sizeof(c));
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> qk;
	cin >> edx >> edy;
	for(int i = 1; i <= qk; i++) {
		char o;
		cin >> X[i] >> Y[i] >> o;

		if(o == 'R') S[i] = 0;
		else if(o == 'D') S[i] = 1;
		else if(o == 'L') S[i] = 2;
		else S[i] = 3;

		for(int j = 0; j <= n + 1; j++) 
			for(int k = 0; k <= m + 1; k++)
				a[i][j][k] = 2;
		for(int j = 1; j <= n; j++) {
			for(int k = 1; k <= m; k++) {
				char ch; cin >> o;
				a[i][j][k] = (o - '0') % 4;
			}
		}
	}

	for(int i = 1; i <= qk; i++)
		getpath(X[i], Y[i], S[i], i);
	calc(1);
	if(ans >= inf) cout << -1 << endl;
	else cout << ans + 1 << endl;
}
```

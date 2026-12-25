吃到史了。

首先 $p_i \ne -1$ 的位置可以直接拿出去。把剩下的从大到小排序，沿用 P8321 的做法。

注意到 $m \le 6$，所以可以记录 $[a_i,a_i+m)$ 的出现情况，由于是个排列可以直接状压，然后枚举是 $<m$ 的具体某个位置匹配还是和 $\ge m$ 的匹配即可，时间复杂度 $O(n^2m 4^m)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
#define pii pair<int,int>
#define fi first
#define se second

const int N = 1e5 + 10;
const int M = (1 << 6) + 2;
const int mod = 998244353;

int n,m,tot;
int c[N],p[N],vis[N],s1[N],s2[N];
int f[2][105][64][64];
pii a[N];

bool cmp (pii x,pii y){ return x.fi > y.fi; }
int popc (int x){ return __builtin_popcount(x); }
void add (int &x,int y){ x += y; if (x >= mod) x -= mod; }
void solve(){
	cin >> n >> m;
	for (int i = 0 ; i <= m ; i++) cin >> c[i];
	int res = 1;
	for (int i = 1 ; i <= n ; i++){
		cin >> p[i];
		if (p[i] == -1) a[++tot] = {i,1};
		else vis[p[i]] = 1,res = res * c[min(abs(i - p[i]),m)] % mod;
	}
	for (int i = 1 ; i <= n ; i++)
		if (!vis[i]) a[++tot] = {i,2};
	sort(a + 1,a + tot + 1,cmp);
	for (int i = 1 ; i <= tot ; i++){
		s1[i] = s1[i - 1] + (a[i].se == 1);
		s2[i] = s2[i - 1] + (a[i].se == 2);
	}
	n = tot / 2;
	f[0][0][0][0] = 1;
	a[0].fi = -999999;
	int cur = 0;
	for (int i = 0 ; i < 2 * n ; i++){
		for (int j = 0 ; j <= i / 2 ; j++){
			for (int sa = 0 ; sa < (1 << m) ; sa++){
				for (int sb = 0 ; sb < (1 << m) ; sb++){
					if (!f[cur][j][sa][sb]) continue;
					int am = s1[i] - j - popc(sa),bm = s2[i] - j - popc(sb);
					if (am < 0 || bm < 0){
						f[cur][j][sa][sb] = 0;
						continue;
					}
					int nsa = 0,nsb = 0;
					for (int x = 0 ; x < m ; x++){
						int t = a[i].fi + x - a[i + 1].fi;
						if (t >= 0 && t < m){
							if ((sa >> x) & 1) nsa |= (1 << t);
							if ((sb >> x) & 1) nsb |= (1 << t);
						}
					}
					if (a[i + 1].se == 1) nsa |= 1;
					if (a[i + 1].se == 2) nsb |= 1;
					add(f[cur ^ 1][j][nsa][nsb],f[cur][j][sa][sb]);
					if (a[i + 1].se == 1){
						add(f[cur ^ 1][j + 1][nsa ^ 1][nsb],f[cur][j][sa][sb] * bm % mod * c[m] % mod);
						for (int x = 0 ; x < m ; x++){
							if (!((sb >> x) & 1)) continue;
							int t = a[i].fi + x - a[i + 1].fi;
							int nb = (t < m ? nsb ^ (1 << t) : nsb);
							add(f[cur ^ 1][j + 1][nsa ^ 1][nb],f[cur][j][sa][sb] * c[min(m,t)] % mod);
						}
					}
					if (a[i + 1].se == 2){
						add(f[cur ^ 1][j + 1][nsa][nsb ^ 1],f[cur][j][sa][sb] * am % mod * c[m] % mod);
						for (int x = 0 ; x < m ; x++){
							if (!((sa >> x) & 1)) continue;
							int t = a[i].fi + x - a[i + 1].fi;
							int na = (t < m ? nsa ^ (1 << t) : nsa);
							add(f[cur ^ 1][j + 1][na][nsb ^ 1],f[cur][j][sa][sb] * c[min(m,t)] % mod);
						}
					}
					f[cur][j][sa][sb] = 0;
				}
			}
		}	
		cur ^= 1;
	}
	int ans = f[cur][n][0][0] * res % mod;
	cout << ans << endl;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while (T--) solve();
	return 0;
}
```

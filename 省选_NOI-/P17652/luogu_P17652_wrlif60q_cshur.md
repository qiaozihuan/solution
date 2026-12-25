简单题。

考虑这个过程，首先歌者的呼喊到达，其次是被歌者所呼喊的节点的呼喊到达。   
设歌者节点编号为 $x$，考虑节点 $v$，发现他一定是被 $x$ 的声音最先传到。这是因为，设 $u$ 是一个中转点，则由三角形的三边关系有 $dist(x,u) + dist(u,v) \ge dist(x,v)$，不如从 $x$ 直接到。

故考虑枚举 $x$，记 $d_i$ 为 $dist(x,i) + dist(i,(0,0))$，则可以将 $d$ 从小到大排序。将距离相等的一批放在一起，记个数为 $cnt_i(1 \le i \le tot)$。然后 DP 可以计算方案数。转移简单，具体转移见代码。

注意精度处理。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 1005,K = 12;
const ll mod = 1e9 + 7;
const double eps = 1e-9;

int n,k;
double a[N],b[N],d[N]; int c[K];
ll cnt[N],f[N][K],C[N][N];
double dist(double X1,double Y1,double X2,double Y2)
{
	double dx = X2 - X1,dy = Y2 - Y1;
	return sqrtl(dx * dx + dy * dy);
}
void solve()
{
	cin >> n >> k;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++) cin >> b[i];
	for(int i = 1; i <= k; i++) cin >> c[i]; c[1]--;
	
	ll ans = 0;
	for(int s = 1; s <= n; s++)
	{
		for(int i = 1; i <= n; i++)
			d[i] = dist(0,0,a[i],b[i]) + dist(a[i],b[i],a[s],b[s]);
		sort(d + 1,d + n + 1); int tot = 0; cnt[++tot] = 1;
		for(int i = 2; i <= n; i++)
			if(fabs(d[i] - d[i - 1]) > eps) cnt[++tot] = 1;
			else cnt[tot]++;
		cnt[1]--;
//		for(int i = 1; i <= n; i++) cout << d[i] << " "; cout << "\n";
		f[0][0] = 1;
		for(int i = 1; i <= tot; i++)
			for(int j = 1; j <= k; j++)
			{
				f[i][j] = f[i - 1][j];
				if(cnt[i] >= c[j])
					f[i][j] = (f[i][j] + f[i - 1][j - 1] * C[cnt[i]][c[j]] % mod) % mod;
			}
		ans = (ans + f[tot][k]) % mod;
	}
	
	cout << ans << "\n";
}

int main()
{
	//freopen("echo.in","r",stdin);
	//freopen("echo.out","w",stdout);
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	for(int i = 0; i <= 1000; i++) C[i][0] = 1;
	for(int i = 1; i <= 1000; i++)
		for(int j = 1; j <= i; j++)
			C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % mod;
	int T; cin >> T; while(T--) solve();
	return 0;
}
*/

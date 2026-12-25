SG 函数板子。

容易发现，操作一次后会把当前矩形划分为一个或两个子矩形，两个部分相互独立。然后就可以 DP 维护 SG 函数了，可以设 $f_{x_1,x_2,y_1,y_2}$ 表示当前矩形的 SG 值，记录的是二维坐标的值域，暴力记忆化。具体地，可以预处理出向左向上有多少个连续的空。枚举行与列即可。可以列出式子：

$$
f_{U} = \underset{A\cup B = U}{\text{mex}}\{f_A\oplus f_B\}
$$

这里面 $A,B,U$ 都是矩形，且 $U$ 可以通过一次合法操作划分为 $A,B$。答案可以枚举第一次操作，如果划分出来的子矩形 $f$ 的异或值不为 $0$，统计答案。

$\Theta(n^5)$ 的实现非常简单。

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>

#define MSOD
using namespace std;
using ll = long long;

const int N = 20;

int n, m;
int cnt[N * 2], up[N][N], lft[N][N], sg[N][N][N][N];
string s[N];
void TEST() {
	cin>>n>>m;
	memset(sg, 0, sizeof sg);
	for(int i = 1 ; i <= n ; i ++) cin>>s[i], s[i] = " " + s[i];
	for(int i = 1 ; i <= n ; i ++) {
		for(int j = 1 ; j <= m ; j ++) {
			up[i][j] = (s[i][j] == '#' ? 0 : up[i - 1][j] + 1);
			lft[i][j] = (s[i][j] == '#' ? 0 : lft[i][j - 1] + 1);
		}
	}
	for(int xl = n ; xl >= 1 ; xl --) {
		for(int xr = xl ; xr <= n ; xr ++) {
			for(int yl = m ; yl >= 1 ; yl --) {
				for(int yr = yl ; yr <= m ; yr ++) {
					memset(cnt, 0, sizeof cnt);
					for(int i = xl ; i <= xr ; i ++) {
						if(lft[i][yr] >= yr - yl + 1) cnt[sg[xl][i - 1][yl][yr] ^ sg[i + 1][xr][yl][yr]] ++;
					}
					for(int i = yl ; i <= yr ; i ++) {
						if(up[xr][i] >= xr - xl + 1) cnt[sg[xl][xr][yl][i - 1] ^ sg[xl][xr][i + 1][yr]] ++;
					}
					while(cnt[sg[xl][xr][yl][yr]]) sg[xl][xr][yl][yr] ++;
				}
			}
		}
	}
	int ans = 0;
	for(int i = 1 ; i <= m ; i ++) {
		if(up[n][i] >= n && !(sg[1][n][1][i - 1] ^ sg[1][n][i + 1][m])) ans += n;
	}
	for(int i = 1 ; i <= n ; i ++) {
		if(lft[i][m] >= m && !(sg[1][i - 1][1][m] ^ sg[i + 1][n][1][m])) ans += m; 
	}
	cout<<ans<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	for(int i = 1 ; i <= TC ; i ++) {
		cout<<"Case #"<<i<<": ";
		TEST();
	}
	return 0;
}
```
::::

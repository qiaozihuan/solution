首先你需要观察到 $r\times c\le 400$，于是 $\min(r,c)\le 20$，于是考虑状压 DP。

下面默认 $r>c$。

但这里状压最优是 $O(3^cr)$，于是介绍一下状压 DP 的衍生算法——轮廓线 DP。

我们发现，对于一个格点 $(i,j)$，实际与它以及后面的点有关的只有 $c$ 个：

（偷一张图）

![](https://cdn.luogu.com.cn/upload/image_hosting/g3ldghsk.png)

例如 DP 到橙色格子，只有蓝色的会影响后面的。

那么设计 $f_{i,j,col,state}$ 表示 DP 到 $(i,j)$，$(i,j)$ 状态为 $col$，轮廓状态为 $state$ 的答案。由于状态跟 $i,j$ 没关系，所以可以滚掉这两维只要 $f_{o,col,state}$ 了。转移是简单的，只需要考虑选或不选。

这样的话时间复杂度 $O(rc2^c)$ 的，可以通过。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for(int i = l; i <= r; i++)
#define req(i,r,l) for(int i = r; i >= l; i--)
#define PII pair<int, int>
#define PLL pair<ll, ll>
#define fir first
#define sec second
#define mkp(x, y) make_pair(x, y)
using namespace std;
const int INF = 1e9;
const int N = 408;
const int p = 998244353;
int n, m, cnt;
int a[N][N];
int tmp[N][N];
PLL operator +(const PLL a, const PLL b) {
	if(a.fir == b.fir) return mkp(a.fir, (a.sec+b.sec)%p);
	return a.fir>b.fir?a:b;
}
PLL f[2][2][1<<20];
int main() {
//	freopen("square5.in","r",stdin);
//	freopen("square.out","w",stdout);
	cin >> n >> m;
	rep(i,1,n) rep(j,1,m) {
		char c; cin >> c;
		a[i][j] = c - '0';
	}
	if(n<m) {
		rep(i,1,n) rep(j,1,m)
			tmp[i][j] = a[i][j];
		rep(i,1,n) rep(j,1,m) 
			a[j][i] = tmp[i][j];
		swap(n, m);
	}
	f[0][0][0] = mkp(0, 1);
	int o = 1;
	rep(i,1,n) {
		rep(j,0,m-1) {
			rep(state,0,(1<<m)-1) {
				f[o][0][state] = 
				f[o][1][state] = mkp(-INF, 0);
				if(a[i][j+1] == 0) {
					if((state & (1<<j)) == 0){
						f[o][0][state] = f[o^1][0][state]+f[o^1][1][state]+
							f[o^1][1][state | (1<<j)]+f[o^1][0][state | (1<<j)]; 
					}
				}
				else if(a[i][j+1] == 2) {
					if(state & (1<<j)){
						f[o][1][state] = f[o^1][0][state ^ (1<<j)]; 
					}
				}
				else {
					if(state & (1<<j)){
						f[o][1][state] = mkp(f[o^1][0][state ^ (1<<j)].fir+1, f[o^1][0][state ^ (1<<j)].sec); 
					}
					else {
						f[o][0][state] = f[o^1][0][state]+f[o^1][1][state]+
							f[o^1][1][state | (1<<j)]+f[o^1][0][state | (1<<j)]; 
					}
				}
			}
			o ^= 1;
		}
		rep(state,0,(1<<m)-1) {
			f[o][0][state] = 
			f[o][1][state] = mkp(-INF, 0);
			f[o][0][state] = f[o^1][0][state]+f[o^1][1][state];
		}
		o ^= 1; 
	}
	PLL ans = mkp(-INF, 0);
	rep(state,0,(1<<m)-1)
		ans = ans+f[o^1][0][state]+f[o^1][1][state];
	cout << ans.fir << " " << ans.sec << "\n";
	return 0;
}
```
:::

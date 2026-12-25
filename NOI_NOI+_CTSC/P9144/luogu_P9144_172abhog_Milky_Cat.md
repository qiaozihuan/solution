写这篇题解的时候除去我自己轻度缩减码量后的版本，是 QOJ 最短解。

令 $f_i$ 表示恰好凑出 $i$ 分的概率。尝试用前面的 $f$ 来推当前 $f$。

看到 $N$ 很小，想到进行一个爆搜。

具体地，我们定义状态 $(i,s,k)$ 表示当前要打第 $i$ 层，待求的 $f$ 值为 $f_k$，当前取到的得分为 $s$，然后分类讨论保守还是激进往下搜。

但是一个大问题是这样转移是有后效性的。所以要二分初值。考虑新值并不会完全由初值贡献，所以具有单调性。

要代码短一点，可以把 $u$ 和 $v$ 全压在一个数组，然后善用宏定义，把循环宏定义掉。

```cpp
#include<bits/stdc++.h>
#define R(i, x) for (int i = 0; i < x; i++)
using namespace std;
int n, m, c, s[10][2];
double u[10][3][2], f[10005];
double dfs(int i, int sum, int N){
	if (i > n)
		return 0;
	double p[2], r[2] = {};
	R(j, 2)
		p[j] = max(f[max(-1, N - (sum + s[i][j]))], dfs(i + 1, sum + s[i][j], N));
	R(k, 2){
		R(j, 2)
			r[k] += p[j] * u[i][j + 1][k];
		r[k] += u[i][0][k] * f[max(-1, N - sum * c / 100)];
	}
	return max(r[0], r[1]);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> c;
	R(i, n){
		R(j, 2)
			cin >> s[i + 1][j];
		R(k, 2){
			double s = 0;
			R(j, 3){
				cin >> u[i + 1][j][k];
				s += u[i + 1][j][k];
			}
			R(j, 3)
				u[i + 1][j][k] /= s;
		}
	}
	f[0] = 1;
	R(i, m){
		double l = 0, r = 1, ans = 0, mid;
		while (l <= r){
			mid = (l + r) / 2;
			f[i + 1] = mid;
			if (dfs(1, 0, i + 1) < mid)
				r = mid - 1e-11;
			else
				ans = mid, l = mid + 1e-11;
		}
		f[i + 1] = ans;
		cout << fixed << setprecision(12) << ans << " ";
	}
	return 0;
}
```

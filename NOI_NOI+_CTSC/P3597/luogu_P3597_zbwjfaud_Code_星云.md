很容易看出来是矩阵乘法，然后考虑到边权很小，把每个点拆成三个点，然后建立超级源点，用于统计全局答案。然后就可以用矩阵快速幂求出 $2$ 的次幂时的答案。具体的，我们用 $f_i$ 表示走了小于等于 $2^i$ 条边时的方案数。为了维护小于等于，我们对超级源点连自环。

然后是很套路的倍增跳找答案。需要注意的是，这道题在矩阵求方案数时要用 unsigned long long 来维护，不然会 WA 3 个点。

```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
#include <algorithm>
using namespace std;
#define int long long

const int N = 205;
int n, m, k, ans;
struct Matrix{
	unsigned long long a[N][N];
	void init(){memset(a, 0, sizeof a);}
};
Matrix operator * (Matrix x, Matrix y){
	Matrix z; z.init();
	for(int i = 0; i <= 3 * n; i ++) 
	  for(int j = 0; j <= 3 * n; j ++)
		for(int k = 0; k <= 3 * n; k ++)
		  z.a[i][j] += x.a[i][k] * y.a[k][j];
	return z;
}
Matrix f[70], Base;

signed main(){
	scanf("%lld %lld %lld", &n, &m, &k); f[0].init(); Base.init();
	for(int i = 1; i <= m; i ++){
		int u, v, w; scanf("%lld %lld %lld", &u, &v, &w);
		f[0].a[u + (w - 1) * n][v] ++;
	}
	for(int i = 1; i <= n; i ++) Base.a[0][i] = f[0].a[i][0] = f[0].a[i][i + n] = f[0].a[i + n][i + 2 * n] = 1;
	f[0].a[0][0] = 1; int i;
	for(i = 1; ; i ++){
		if(i == 65){puts("-1"); return 0;}
		f[i] = f[i - 1] * f[i - 1];
		Matrix tmp = Base * f[i];
		if(tmp.a[0][0] - n >= k) break;
	}
	for(; i >= 0; i --){
		Matrix tmp = Base * f[i];
		if(tmp.a[0][0] - n < k) Base = tmp, ans += (1ll << i);
	}
	printf("%lld\n", ans); return 0;
}
```

我们考虑算贡献，枚举两个位置 $i,j$，钦定结束时填的数为 $A,B$，我们只需要对这个东西计数即可求出答案。

那么我们观察一次交换对上面这个状态的影响，发现 $i,j$ 上填的数只可能是 $A,B$，或者其他在排列中的数，我们将其称之为 $C$ （显然 $C$ 是什么对我们没有影响）。

那我们可以计算交换一次后，一个状态会变成那些状态。以当前状态为 $AB$ 举例：

$AB$：不能选到 $A,B$ 以内的数，方案数为 $(n - 2)(n - 3)/2$

$AC$：随便找一个 $C$ 和 $B$ 交换，方案数为 $(n - 2)$

$BA$：方案数为 $1$

$BC$：显然无法一步到达

$CA$：显然无法一步到达

$CB$：随便找一个 $C$ 和 $A$ 交换，方案数为 $(n - 2)$

$CC$：显然无法一步到达

那发现每次算贡献就是做 $k$ 次交换后最终结果为 $BA$ 的方案数，可以矩阵快速幂优化。

进一步的，发现两次算贡献之间只有初始情况不同，所以我们考虑算出每种初始情况都出现了多少次，可以直接树状数组简单计算。以 $AC$ 举例：

枚举 $A$，那么 $i,A$ 是已经确定的，我们只需要找一个大于 $A$ 的 $B$，再在 $i$ 之后找一个 $j$ 并且使得 $B$ 的出现位置不为 $j$ 即可（否则状态会变为 $AB$），显然树状数组扫一遍即可维护。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MOD = 1e9 + 7,MX = 5e5 + 7;
struct mat{
	int n,m,a[16][16] = {};
};
mat operator * (const mat a,const mat b){
	mat ret;ret.n = a.n;ret.m = b.m;
	for(int i = 0;i < a.n;i++)
		for(int j = 0;j < a.m;j++)
			for(int k = 0;k < b.m;k++)
				ret.a[i][k] = (ret.a[i][k] + 1ll * a.a[i][j] * b.a[j][k] % MOD) % MOD;
	return ret;
}
mat operator ^ (const mat a,int b){
	mat ret;ret.n = a.n;ret.m = a.m;mat x = a;
	for(int i = 0;i < ret.n;i++)ret.a[i][i] = 1;
	while(b){
		if(b & 1)ret = ret * x;
		x = (x * x);
		b >>= 1;
	}
	return ret;
}

int ksm(int a,int b){
	int ret = 1;
	while(b){
		if(b & 1)ret = 1ll * ret * a % MOD;
		a = 1ll * a * a % MOD;
		b >>= 1;
	}
	return ret;
}

int a[MX],s[MX];

int lowbit(int x){return x & -x;}

signed main(){
	freopen("mksort.in","r",stdin);
	freopen("mksort.out","w",stdout);
	int n,k;cin >> n >> k;
	mat ret;mat ans;ans.n = 1;ans.m = 7;
	long long C = 1ll * (n - 2) * (n - 3) / 2;
	ret.n = ret.m = 7;
	ret.a[0][0] = C % MOD;ret.a[0][1] = n - 2;ret.a[0][2] = 1;ret.a[0][3] = 0;ret.a[0][4] = 0;ret.a[0][5] = n - 2;ret.a[0][6] = 0;
	ret.a[1][0] = 1;ret.a[1][1] = (1ll * C + (n - 3)) % MOD;ret.a[1][2] = 0;ret.a[1][3] = 1;ret.a[1][4] = 1;ret.a[1][5] = 0;ret.a[1][6] = n - 3;
	ret.a[2][0] = 1;ret.a[2][1] = 0;ret.a[2][2] = C % MOD;ret.a[2][3] = n - 2;ret.a[2][4] = n - 2;ret.a[2][5] = 0;ret.a[2][6] = 0;
	ret.a[3][0] = 0;ret.a[3][1] = 1;ret.a[3][2] = 1;ret.a[3][3] = (C + (n - 3)) % MOD;ret.a[3][4] = 0;ret.a[3][5] = 1;ret.a[3][6] = n - 3;
	ret.a[4][0] = 0;ret.a[4][1] = 1;ret.a[4][2] = 1;ret.a[4][3] = 0;ret.a[4][4] = (C + (n - 3)) % MOD;ret.a[4][5] = 1;ret.a[4][6] = n - 3;
	ret.a[5][0] = 1;ret.a[5][1] = 0;ret.a[5][2] = 0;ret.a[5][3] = 1;ret.a[5][4] = 1;ret.a[5][5] = (C + (n - 3)) % MOD;ret.a[5][6] = n - 3;
	ret.a[6][0] = 0;ret.a[6][1] = 1;ret.a[6][2] = 0;ret.a[6][3] = 1;ret.a[6][4] = 1;ret.a[6][5] = 1;ret.a[6][6] = (C + 2 * (n - 4) + 1) % MOD;
	for(int i = 1;i <= n;i++)cin >> a[i];
	long long c1 = 0,c2 = 0;
	for(int i = 1;i <= n;i++){
		int cur = 0;
		for(int j = a[i];j >= 1;j -= lowbit(j))cur += s[j];
		c1 += cur;
		ans.a[0][4] = (ans.a[0][4] + 1ll * (n - a[i]) * (i - 1) - (i - 1 - cur)) % MOD;
		ans.a[0][5] = (ans.a[0][5] + 1ll * (a[i] - 1) * (i - 1) - cur) % MOD;
		for(int j = a[i];j <= n;j += lowbit(j))s[j]++;
	}
	for(int i = 1;i <= n;i++)s[i] = 0;
	for(int i = n;i >= 1;i--){
		int cur = 0;
		for(int j = a[i];j >= 1;j -= lowbit(j))cur += s[j];
		ans.a[0][1] = (ans.a[0][1] + 1ll * (n - a[i]) * (n - i) - (n - i - cur)) % MOD;
		ans.a[0][3] = (ans.a[0][3] + 1ll * (a[i] - 1) * (n - i) - cur) % MOD;
		for(int j = a[i];j <= n;j += lowbit(j))s[j]++;
	}
	c1 = c1 % MOD;c2 = (1ll * n * (n - 1) / 2 - c1) % MOD;
	ans.a[0][0] = c1;ans.a[0][2] = c2;ans.a[0][6] = (1ll * n * (n - 1) / 2) % MOD * (((n - 2) * (n - 3) / 2) % MOD) % MOD;
	ans = ans * (ret ^ k);
	cout << ans.a[0][2] << '\n';
	return 0;
}
```

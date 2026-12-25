题目大意，给定 $C_i$ 和 $w_{i,j}$，求给出一对 $x,y$ 使得 $(\sum_{i=1}^{k-1} C_i| w_{x,i}-w_{y,i}|)-C_k| w_{x,k}-w_{y,k}|$ 最大。

首先 $C_i | w_i-w_j|=| C_iw_i-C_iw_j|$，发现 $C$ 可以乘进所有的属性 $w_{i,j}$ 中做，结果是不会变的。为了方便，下面的 $w_{i,j}$ 都是乘了 $C$ 的。

发现如果加上绝对值很难想，可以先去掉绝对值试试看：求一对 $x,y$ 使得 $(\sum_{i=1}^{k-1} w_{x,i}-w_{y,i})-(w_{x,k}-w_{y,k})=(\sum_{i=1}^{k-1} w_{x,i}) +(\sum_{i=1}^{k-1}-w_{y,i})-w_{x,k}+w_{y,k}$ 最大。

于是我们想到一个解法，使用 $f_y$ 表示前 $y$ 个中最大的 $(\sum_{i=1}^{k-1}-w_{y,i})+w_{y,k}$。枚举第 $x$ 个生物，答案就是 $(\sum_{i=1}^{k-1}+w_{x,i})-w_{x,k}+\max(f_{x-1})$，即可 $O(n)$ 维护。

再次简化，我们可以把权值为 $-1$ 的属性 $k$ 先去掉。由于题目加上了绝对值，我们可以考虑暴力维护正负情况，如 $\sum_{i=1}^{k-1} (w_{x,i}-w_{y,i})(-1)^s$。我们只需要枚举每一位的 $s$。显然如果 $s$ 正确，答案必为最大值。

仿照上面的解法，拆开有 $\sum_{i=1}^{k-1} w_{x,i}(-1)^s+\sum_{i=1}^{k-1} w_{y,i}(-1)^{s-1}$。使用 $f_{y,s}$ 表示前 $y$ 个中正负情况为 $s$ 的最大的 $\sum_{i=1}^{k-1} w_{y,i}(-1)^{s}$，第 $x$ 位的答案显然为 $\max((\sum_{i=1}^{k-1} w_{x,i}(-1)^{s})+f_{x-1,\neg s})$，然后答案即可 $O(n2^k)$ 维护。

回到原题目，由于属性 $k$ 要乘以 $-1$，枚举正负情况**不满足**如果 $s$ 正确则答案为最大值的推论。

我们可以按照属性 $k$ 从小到大排序，那么后面的属性一定大于前面的属性 $k$。

原式子变为了 $(\sum_{i=1}^{k-1} | w_{x,i}-w_{y,i}|)-w_{x,k}+w_{y,k}$，我们维护 $f_{y,s}$ 表示前 $y$ 个中正负情况为 $s$ 的最大的 $\sum_{i=1}^{k-1} w_{y,i}(-1)^{s}+w_{y,k}$，第 $x$ 位的答案显然为 $\max((\sum_{i=1}^{k-1} w_{x,i}(-1)^{s})-w_{x,k}+f_{x-1,\neg s})$，答案即可 $O(n2^k)$ 维护。

```c++
#include <cstdio>
#include <algorithm>
#define N 100010
#define K 10
#define ll long long
using namespace std;
ll n, k, ans = -1e15, pos1, pos2;
ll c[N];
struct node {
	ll a[K], pos;
} d[N];
// 前i个状态 +dk 
struct node2 {
	ll val, pos;
} f[N][1<<5];
bool cmp(node x, node y) {
	return x.a[k] < y.a[k];
}
ll fun(ll x) {
	ll res = 0;
	for(ll i = 0; i < k-1; i++) {
		if((x & (1<<(i))) == 0) res |= (1<<i);
	}
	return res;
}
int main() {
	scanf("%lld %lld", &n, &k);
	for(ll i = 1; i <= k; i++) {
		scanf("%lld", &c[i]);
	}
	for(ll i = 1; i <= n; i++) {
		d[i].pos = i;
		for(ll j = 1; j <= k; j++) {
			scanf("%lld", &d[i].a[j]);
			d[i].a[j] *= c[j];
		}
	}
	for(ll s = 0; s < (1 << (k-1)); s++) {
		f[0][s].val = -1e15;
	}
	
	sort(d+1, d+1+n, cmp);
	
	
	for(ll i = 1; i <= n; i++) {
		for(ll s = 0; s < (1 << (k-1)); s++) {
			f[i][s] = f[i-1][s];
			ll sum = 0;
			for(ll j = 1; j < k; j++) {
				if(s & (1<<(j-1))) sum += d[i].a[j];
				else sum -= d[i].a[j];
			}
			if(sum + d[i].a[k] > f[i][s].val) {
				f[i][s].val = sum + d[i].a[k];
				f[i][s].pos = d[i].pos;
			}
			if(i != 1 && sum - d[i].a[k] + f[i-1][fun(s)].val > ans) {
				ans = sum - d[i].a[k] + f[i-1][fun(s)].val;
				pos1 = f[i-1][fun(s)].pos;
				pos2 = d[i].pos;
			}
		}
	}
	printf("%lld %lld\n%lld", pos1, pos2, ans);
} 
```

看上去好恐怖的题目，求所有区间的最大独立集之和。

考虑分治（~~别问我为什么，因为今天上的专题叫分治、分块与莫队~~）。

假设当前处理的是 $[l,r]$ 的答案。记 $mid=\dfrac{l+r}{2}$。我们的核心思路是每次处理所有包含 $mid$ 的区间，然后递归处理 $[l,mid]$ 和 $[mid+1,r]$ 的区间。

如何处理过 $mid$ 的区间？显然这个区间可以由 $[x,mid]$ 和 $[mid+1,y]$ 这种一个后缀和一个前缀拼接起来。

考虑求出 $\forall x\in[l,mid],f(x,mid)$ 和 $\forall x\in[mid+1,r],f(mid+1,x)$ 的值（记为 $a(x),b(x)$）。这个可以直接线性 DP。

但是两边拼接的时候，如果 $mid$ 位置选了，那么 $mid+1$ 就不能选，这是一个比较棘手的问题，因为我们不知道最大独立集包不包含这两个位置。

所以再求出 $\forall x\in[l,mid-1],f(x,mid-1)$ 和 $\forall x\in[mid+2,r],f(mid+2,x)$ 的值（记为 $c(x),d(x)$）。

那么过 $mid$ 的所有区间的答案显然就是 $\sum \max\{a_l+d_r,b_l+c_r\}$。

这个不好快速求，考虑将其拆开。

取 $b_l+c_r$ 时，一定满足 $a_l+d_r<b_l+c_r$，移项得到 $a_l-b_l<c_r-d_r$，是个二维数点问题。

我们按 $a_l-b_l$ 从小到大排序，这样的话取 $b_l+c_r$ 的区间一定是一个前缀。

所以对于每一个 $r$，显然可以二分出一个临界点，计算贡献的时候预处理 $b_l$ 的前缀和、$a_l$ 的后缀和即可。

感觉不是很难啊，重点在于想到要用分治？

时间复杂度 $O(n\log^2n)$。

小破题细节不少。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int N = 1e5 + 10;
const ll P = 1e9 + 7;
int n;
ll ans, a[N], sf[N], sg[N];

struct xyr{
	ll fl, gl;
	bool operator < (const xyr &Chl){
		return fl - gl < Chl.fl - Chl.gl;
	}
} f[N];

struct chl{
	ll fr, gr;
} f1[N];


void solve(int l, int r){
	if(l == r)
		return (ans += a[l]) %= P, void();
	int mid = (l + r) >> 1;
	solve(l, mid);
	solve(mid + 1, r);
	
	f[mid + 1].fl = 0, f[mid].fl = a[mid];
	f[mid].gl = 0, f[mid - 1].gl = a[mid - 1];
	for(int i=mid-1;i>=l;i--){
		f[i].fl = max(f[i + 1].fl, f[i + 2].fl + a[i]);
		if(i != mid - 1)
			f[i].gl = max(f[i + 1].gl, f[i + 2].gl + a[i]);
	}
	
	f1[mid].fr = 0, f1[mid + 1].fr = a[mid + 1];
	f1[mid + 1].gr = 0, f1[mid + 2].gr = a[mid + 2];
	for(int i=mid+2;i<=r;i++){
		f1[i].fr = max(f1[i - 1].fr, f1[i - 2].fr + a[i]);
		if(i != mid + 2){
			f1[i].gr = max(f1[i - 1].gr, f1[i - 2].gr + a[i]);
			
		}
	}
	sort(f + l, f + mid + 1);
	sf[mid + 1] = sg[l - 1] = 0;
	for(int i=mid;i>=l;i--)
		sf[i] = (sf[i + 1] + f[i].fl);//a 后缀和 
	for(int i=l;i<=mid;i++)
		sg[i] = (sg[i - 1] + f[i].gl);//b 前缀和 
	for(int i=mid+1;i<=r;i++){
		int id = lower_bound(f + l, f + mid + 1, (xyr){f1[i].fr, f1[i].gr}) - f - 1;
		(ans += sf[id + 1] % P + 1ll * f1[i].gr * (mid - id) % P) %= P;
		(ans += sg[id] % P + 1ll * f1[i].fr * (id - l + 1) % P) %= P;
//		cout << sg[id] << ' ' << f1[i].fr << ' ' << id - l + 1 << endl;
	}
}

int main(){
	scanf("%d", &n);
	for(int i=1;i<=n;i++)
		scanf("%lld", &a[i]);
	solve(1, n);
	printf("%lld\n", ans);
	return 0; 
}
/*
5
2 5 3 2 5

82
*/
```

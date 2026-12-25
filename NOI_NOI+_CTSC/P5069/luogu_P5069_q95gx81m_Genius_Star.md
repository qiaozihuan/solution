[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/18765898)

### 思路：

考虑这个操作有什么深层次的性质，若操作 $x$，是将 $a_{x - 1}, a_x, a_{x + 1}$ 同时减去 $1$，那么无论如何 $a_{x - 1}$ 与 $a_{x + 1}$ 都是 $\le a_x$ 的，那么不可能操作 $a_{x - 1}, a_{x + 1}$。

那么问题转化为求所有被操作过的数的和，即每次选择序列中最大值所在的位置 $x$，然后算上 $a_x$ 的贡献后删除 $a_{x - 1}, a_x, a_{x + 1}$，最后删空后的贡献总和就是答案。

感觉可以合并？于是考虑使用线段树维护，但是单纯这样维护的话可能左区间的右端点与右区间的左端点同时取到，因为不能取相邻的，所以不合法。

故考虑多维护一些左右端点的限制，令 $s(l, r)_{0/1/2/3}$ 分别表示在“左右端点都要管”，“不用管左端点”，“不用管右端点”，“左右端点都不用管”这四种情况下 $[l, r]$ 的贡献。

然后我们还需要设 $lf(l, r)_{0/1/2/3}, rf(l, r)_{0/1/2/3}$ 分别表示左/右端点在上述这些情况下是否操作过，进行辅助的转移。

这里提一下如何进行合并：

- 若 $rf(l, mid)_0 = lf(mid + 1, r)_0 = 1$，那么此时取到相邻的了，不合法：

  - 我们需要比较 $a_{mid}$ 与 $a_{mid + 1}$ 的大小关系，若 $a_{mid} \ge a_{mid + 1}$，那么肯定是取 $a_{mid}$，故有 $lf(l, r)_0 = lf(l, mid)_0, rf(l, r)_0 = rf(mid + 1, r)_1, s(l, r)_0 = s(l, mid)_0 + s(mid + 1, r)_1$（即右区间算上忽略 $mid + 1$ 的贡献）；若 $a_{mid} < a_{mid + 1}$，按照上面做即可。
  
- 否则不会发生冲突，直接 $lf(l, r)_0 = lf(l, mid)_0, rf(l, r)_0 = rf(mid + 1, r)_0, s(l, r)_0 = s(l, mid)_0 + s(mid + 1, r)_0$ 继承即可。

对于其他的合并是类似的，这里就不说了，时间复杂度为 $O(N \log N)$。

[**link**](https://www.luogu.com.cn/record/207476515)

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10; 
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct Node{
	int l, r;
	bool lf[4], rf[4];
	ll s[4];
}X[N << 2];
int n, q, x, y;
int a[N];
inline void pushup(int k){
	int mid = (X[k].l + X[k].r) >> 1;
	if(X[k << 1].rf[0] && X[k << 1 | 1].lf[0]){
		if(a[mid] >= a[mid + 1]){
			X[k].lf[0] = X[k << 1].lf[0], X[k].rf[0] = X[k << 1 | 1].rf[1];
			X[k].s[0] = X[k << 1].s[0] + X[k << 1 | 1].s[1];
		}
		else{
			X[k].lf[0] = X[k << 1].lf[2], X[k].rf[0] = X[k << 1 | 1].rf[0];
			X[k].s[0] = X[k << 1].s[2] + X[k << 1 | 1].s[0];
		}
	}
	else{
		X[k].lf[0] = X[k << 1].lf[0], X[k].rf[0] = X[k << 1 | 1].rf[0];
		X[k].s[0] = X[k << 1].s[0] + X[k << 1 | 1].s[0];
	}
	if(X[k << 1].rf[1] && X[k << 1 | 1].lf[0]){
		if(a[mid] >= a[mid + 1]){
			X[k].lf[1] = X[k << 1].lf[1], X[k].rf[1] = X[k << 1 | 1].rf[1];
			X[k].s[1] = X[k << 1].s[1] + X[k << 1 | 1].s[1];
		}
		else{
			X[k].lf[1] = X[k << 1].lf[3], X[k].rf[1] = X[k << 1 | 1].rf[0];
			X[k].s[1] = X[k << 1].s[3] + X[k << 1 | 1].s[0];
		}
	}
	else{
		X[k].lf[1] = X[k << 1].lf[1], X[k].rf[1] = X[k << 1 | 1].rf[0];
		X[k].s[1] = X[k << 1].s[1] + X[k << 1 | 1].s[0];
	}
	if(X[k << 1].rf[0] && X[k << 1 | 1].lf[2]){
		if(a[mid] >= a[mid + 1]){
			X[k].lf[2] = X[k << 1].lf[0], X[k].rf[2] = X[k << 1 | 1].rf[3];
			X[k].s[2] = X[k << 1].s[0] + X[k << 1 | 1].s[3];
		}
		else{
			X[k].lf[2] = X[k << 1].lf[2], X[k].rf[2] = X[k << 1 | 1].rf[2];
			X[k].s[2] = X[k << 1].s[2] + X[k << 1 | 1].s[2];
		}
	}
	else{
		X[k].lf[2] = X[k << 1].lf[0], X[k].rf[2] = X[k << 1 | 1].rf[2];
		X[k].s[2] = X[k << 1].s[0] + X[k << 1 | 1].s[2];
	}
	if(X[k << 1].rf[1] && X[k << 1 | 1].lf[2]){
		if(a[mid] >= a[mid + 1]){
			X[k].lf[3] = X[k << 1].lf[1], X[k].rf[3] = X[k << 1 | 1].rf[3];
			X[k].s[3] = X[k << 1].s[1] + X[k << 1 | 1].s[3];
		}
		else{
			X[k].lf[3] = X[k << 1].lf[3], X[k].rf[3] = X[k << 1 | 1].rf[2];
			X[k].s[3] = X[k << 1].s[3] + X[k << 1 | 1].s[2];
		}
	}
	else{
		X[k].lf[3] = X[k << 1].lf[1], X[k].rf[3] = X[k << 1 | 1].rf[2];
		X[k].s[3] = X[k << 1].s[1] + X[k << 1 | 1].s[2];
	}
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		X[k].s[0] = a[l];
		X[k].lf[0] = X[k].rf[0] = 1;
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int i){
	if(X[k].l == i && i == X[k].r){
		X[k].s[0] = a[i];
		return ;
	}
	int mid = (X[k].l + X[k].r) >> 1;
	if(i <= mid)
	  update(k << 1, i);
	else
	  update(k << 1 | 1, i);
	pushup(k);
}
bool End;
int main(){
	n = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	build(1, 1, n);
	q = read();
	while(q--){
		x = read(), y = read();
		a[x] = y;
		update(1, x);
		write(X[1].s[0]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```

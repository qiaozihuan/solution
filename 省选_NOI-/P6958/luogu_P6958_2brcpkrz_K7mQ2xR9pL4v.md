二分一个 $x$ 表示 $ans \leq x$ 的个数，那么只需要找到第一个 $\geq k$ 的就是答案，单调性显然。

我们发现对于两个区间 $[a,a+r-1],[b,b+r-1]$ 来说，他们只有两种情况，交与不交，于是考虑分类讨论计算出这两种的个数。

- 不交

  这个是简单的，我们对于每个区间处理它的 $b_i-a_i$，那么就是我们如果选这个区间的话就会增加这么多，自然地考虑按大小排序后二维数点，比如可以枚举 $b$ 然后查询 $x \leq b-r$ 的 $a$ 个数。

- 交

  那么被覆盖的区间就变成了一个“五段式”，为 $\texttt{abcba}$ 样子的，还是考虑维护 $s1_i=b_i-a_i+s1_{i-1}$ 和 $s2_i=c_i-a_i+s2_{i-1}$，这样子我们就可以通过前缀和快速得出组合出的答案是多少，这个 $\texttt{bcb}$ 段的四个端点分别是 $a,b,a+r-1,b+r-1$，同样的二位数点即可。

```cpp
const int N = 1e5 + 19;
int a[N], b[N], c[N], n, m, r, k;
pii A[N], B[N], C[N];
struct BIT {
	int t[N];
	void clear() {
		for (int i=0;i<N;++i) t[i]=0;
	}
	void add(int x, int s) {
		while (x < N) {
			t[x] += s; 
			x += lowbit(x);
		}
	}
	int ask(int x, int ans = 0) {
		while (x > 0) {
			ans += t[x];
			x -= lowbit(x);
		} return ans;
	}
	int query(int l, int r) { return ask(r) - ask(l-1); }
} bit;
int check(int x) {
	int tot = 0;
	bit.clear();
	for (int i=m,j=1;i;--i) {
		while (j<=m&&A[i].F+A[j].F<=x) bit.add(A[j++].S,1);
		tot+=bit.ask(A[i].S-r);
	}
	bit.clear();
	for (int i=m,j=1;i;--i) {
		while (j<=m&&B[i].F+C[j].F<=x) bit.add(C[j++].S,1);
		tot+=bit.query(B[i].S-r+1,B[i].S-1);
	}
	return tot >= k;
}
signed main() {
	read(n, r, k); m = n - r + 1;
	for (int i=1;i<=n;++i) read(a[i]);
	for (int i=1;i<=n;++i) b[i]=b[i-1]+read()-a[i];
	for (int i=1;i<=n;++i) c[i]=c[i-1]+read()-a[i];
	for (int i=1;i<=m;++i) {
		A[i]={b[i+r-1]-b[i-1],i};
		B[i]={-c[i-1]+b[i-1]+b[i+r-1],i};
		C[i]={c[i+r-1]-b[i-1]-b[i+r-1],i};
	}
	sort(A+1,A+1+m); sort(B+1,B+1+m); sort(C+1,C+1+m);
	int l=0,r=1e18;
	while (l < r) {
		int mid=(l+r)>>1;
		if (check(mid)) r=mid;
		else l=mid+1;
	}
	for (int i=1;i<=n;++i) r+=a[i];
	write(r);
	return 0;
}
```

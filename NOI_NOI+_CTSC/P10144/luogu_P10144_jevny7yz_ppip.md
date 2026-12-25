[题目传送门](/problem/P10144)

先将 $h'$ 改为 $L-h$。

考虑查询整个序列是否符合要求怎么做。

首先有结论：如果存在一个 $L$，使得对于序列中任意相邻三个位置，都能找到一种选择单调的 $r$ 的方式，那么整个序列一定也可以。归纳证明即可，大概分讨一下三个位置六个数的大小关系。

现在我们只需要满足序列中任意相邻三个的限制。

同样的，对六个数之间的大小关系进行分讨，可以发现相邻三个数要能选出 $r$，其符合要求的 $L$ 一定是一个区间。于是问题转化为求若干区间的并是否为空，这是平凡的。

对于原问题，考虑尺取，每次需要支持加入一个区间，删除一个区间，查询当前所有区间的并是否为空。单调队列维护左端点最大值和右端点最小值即可。复杂度线性。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N(5e5);
long long h[N+5],H[N+5];
int L[N+5],R[N+5],le[N+5];
template <typename Cp>
struct Q {
	int *a,q[N+5],L,R,e;
	void push(int x) {
		while (R-L&&Cp()(a[x],a[q[R-1]])) --R;
		q[R++]=x;
	}
	void pop(int x) { if (q[L]<=x) ++L;	}
	int operator()() { return R-L?a[q[L]]:e; }
	Q(int *x,int i):a{x},L{0},R{0},e{i} {}
};
Q<less<int>> tp(R,1e9);
Q<greater<int>> bt(L,0);
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	int n;cin>>n;
	vector<long long> w;
	for (int i{1};i<=n;++i) cin>>h[i];
	for (int i{2};i<=n;++i) le[i]=(h[i]>h[i-1]?-1:h[i]<h[i-1]),H[i]=h[i]+h[i-1],w.push_back(H[i]);
	sort(w.begin(),w.end());
	w.erase(unique(w.begin(),w.end()),w.end());
	for (int i{2};i<=n;++i) H[i]=lower_bound(w.begin(),w.end(),H[i])-w.begin();
	int m(w.size());
	for (int i{3};i<=n;++i) {
		L[i]=0;R[i]=m;
		if (!le[i]&&!le[i-1]) swap(L[i],R[i]);
		if (le[i-1]>le[i]) R[i]=max(H[i-1],H[i]);
		if (le[i-1]<le[i]) L[i]=min(H[i-1],H[i])+1;
	}
	int r{1};
	long long ans{0};
	for (int l{1};l<=n;++l) {
		while (r<n) {
			if (r-l<1) ++r;
			else {
				int xl{max(bt(),L[r+1])},xr{min(tp(),R[r+1])};
				if (xl<=xr) ++r,bt.push(r),tp.push(r);
				else break;
			}
		}
		ans+=r-l;
		if (r>=l+2) bt.pop(l+2),tp.pop(l+2);
	}
	cout<<ans<<endl;
	return 0;
}
```

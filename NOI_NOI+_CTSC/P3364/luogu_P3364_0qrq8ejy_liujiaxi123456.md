## 关键词：三维偏序，CDQ 分治，整体 DP
### 思路：
先写式子，将等级、力量、智力、攻击力分别记为 $a,b, c, d$。

则需要满足下列关系式：
- $ a_i \le a_j $
- $ d_i \le b_j $
- $ c_i \le d_j $

然后就是 CDQ 分治整体 DP 的模板了。
### 实现：
先对第一维排序。

在 CDQ 分治的过程中，先递归左边，再用左边更新右边，最后递归右边。

更新过程中，先通过排序降掉第二维，第三维用树状数组+双指针解决。
### 复杂度：
时间：$ O(n\log^2n)$\
空间：$ O(n)$
### Code：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn = 1e5+5;
int M;

class BinaryIndexedTree {
private:
	int tree[Maxn];
	inline int lowbit(const int &t) { return t&-t; }
public:
	inline void ins(int t, int val) { for(; t<=M; t+=lowbit(t)) tree[t] = max(tree[t], val); }
	inline void del(int t) { for(; t<=M; t+=lowbit(t)) tree[t] = 0; }
	inline int Ask(int t) { int res = 0; for(; t; t-=lowbit(t)) res = max(res, tree[t]); return res; }
} bit;

namespace Josh_zmf {
	
	int N, f[Maxn], hash[Maxn];
	struct node { int a, b, c, d, dd; } a[Maxn];

	inline void solve(int l, int r) {
		if(l == r)	return f[l]++, void();
		int mid = (l+r)>>1;
		solve(l, mid);
		sort(a+l, a+mid+1, [](const node &a, const node &b) { return a.d < b.d; } );
		sort(a+mid+1, a+r+1, [](const node &a, const node &b) { return a.b < b.b; } );
		for(int i=l, j=mid+1; j<=r; j++) {
			for(; i<=mid && a[i].d<=a[j].b; i++)	bit.ins(a[i].c, f[a[i].a]);
			f[a[j].a] = max(f[a[j].a], bit.Ask(a[j].dd));
		}
		for(int i=l; i<=mid; i++)	bit.del(a[i].c);
		sort(a+l, a+mid+1, [](const node &a, const node &b) { return a.a < b.a; } );
		sort(a+mid+1, a+r+1, [](const node &a, const node &b) { return a.a < b.a; } );
		solve(mid+1, r);
	}

	inline int main() {
		cin>> N;
		for(int i=1; i<=N; i++) {
			cin>> a[i].a>> a[i].b>> a[i].c>> a[i].d;
			hash[++M] = a[i].c;
		}
		sort(a+1, a+1+N, [](const node &a, const node &b) { return a.a < b.a; } );
		sort(hash+1, hash+1+M), M = unique(hash+1, hash+1+M) - (hash+1);
		for(int i=1; i<=N; i++) {
			a[i].a = i;
			a[i].c = lower_bound(hash+1, hash+1+M, a[i].c) - hash;
			a[i].dd = upper_bound(hash+1, hash+1+M, a[i].d) - hash-1;
		}
		solve(1, N); int ans = 0;
		for(int i=1; i<=N; i++)	ans = max(ans, f[i]);
		cout<< ans;
		return 0;
	}

}

int main() {
	Josh_zmf::main();
	return 0;
}
```
### 结语：
都看到这里了，点个赞再走吧。：）

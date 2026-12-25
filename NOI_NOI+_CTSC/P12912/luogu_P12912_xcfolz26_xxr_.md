好题

正难则反，考虑当 $k = n$ 的时候答案显然是 $\sum_{i = 1} ^ n a_i$，考虑一个一个地删数。

设我们当前选了 $k$ 个数，在原序列中的相对顺序下是 $w_1,w_2,\cdots,w_k$，考虑如果删除一个数 $w_i,1\leq i\leq k$ 的条件是什么，首先肯定不能让选完 $w_1$ 到 $w_{i - 1}$ 的时候剩余的钱够买 $w_i$，其次还需要剩余的钱购买 $w_{i + 1}$ 到 $w_k$，所以自然有能删除 $w_i$ 的充要条件是 $w_i > \sum_{j = i + 1} ^ k w_j$，由于题目要求最小化背包容量，所以肯定每次选合法删除的权值最大的 $w_i$ 删除，线段树叶子维护 $w_i - \sum_{j = i + 1} ^ n w_j$ 的值，支持动态修改即可，每次从 $k\rightarrow k - 1$，就遍历一遍线段树所有合法的点，把点放到一个大根堆里，然后标记这个位置，保证以后不能再进行访问，不难发现这样每个叶子会遍历一次，总复杂度 $O(n\log n)$。

代码：
```cpp
#include <iostream>
#include <queue>
#include <queue>
#define int long long
constexpr int N = 5e5 + 5;
int ma[N << 2],n,add_tag[N << 2],w[N],sum[N],ans[N];
inline int ls(int x){
	return x << 1;
}
inline int rs(int x){
	return x << 1 | 1;
}
inline void push_up(int x){
	ma[x] = std::max(ma[ls(x)],ma[rs(x)]);
}
inline void tag(int x,int k){
	ma[x] += k;
	add_tag[x] += k;
}
inline void push_down(int x){
	if(add_tag[x]){
		tag(ls(x),add_tag[x]);
		tag(rs(x),add_tag[x]);
		add_tag[x] = 0;
	}
}
inline void build(int u,int l,int r){
	if(l == r){
		ma[u] = w[l] - (sum[n] - sum[l]);
		return;
	}
	int mid = (l + r) >> 1;
	build(ls(u),l,mid);
	build(rs(u),mid + 1,r);
	push_up(u);
}
std::priority_queue<std::pair<int,int>> Q;
inline void solve(int x,int l,int r,int ql,int qr){
	if(l == r){
		Q.push({w[l],l});
		ma[x] = -1e9;
		return;
	}
	int mid = (l + r) >> 1;
	push_down(x);
	if(ql <= mid){
		if(ma[ls(x)] > 0){
			solve(ls(x),l,mid,ql,qr);
		}
	}
	if(qr > mid){
		if(ma[rs(x)] > 0){
			solve(rs(x),mid + 1,r,ql,qr);
		}
	}
	push_up(x);
}
inline void upd(int x,int l,int r,int ql,int qr,int val){
	if(ql > qr) return;
	if(ql <= l && qr >= r) return tag(x,val),void();
	int mid = (l + r) >> 1;
	push_down(x);
	if(ql <= mid) upd(ls(x),l,mid,ql,qr,val);
	if(qr > mid) upd(rs(x),mid + 1,r,ql,qr,val);
	push_up(x);
}
signed main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
//	int n;/
	std::cin >> n;
	for(int i = 1; i <= n; ++ i) std::cin >> w[i];
//	std::sort(w + 1,w + n + 1);
	for(int i = 1; i <= n; ++ i) sum[i] = sum[i - 1] + w[i];
	build(1,1,n);
	ans[n] = sum[n];
	for(int i = n - 1; i >= 1; -- i){
		solve(1,1,n,1,n);
		auto u_max = Q.top();
		Q.pop();
//		std::cout << u_max.first << '\n';
		ans[i] = ans[i + 1] - u_max.first;
//		std::cout << i << ' ' << u_max.first << ' ' << u_max.second << '\n';
		upd(1,1,n,1,u_max.second - 1,u_max.first);
	}
	for(int i = 1; i <= n; ++ i){
		std::cout << ans[i] << ' ';
	}
	return 0;
}
```

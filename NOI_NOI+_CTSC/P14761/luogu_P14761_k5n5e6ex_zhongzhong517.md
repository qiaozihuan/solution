## 题意
给定一个初始为空的括号序列，每次插入一个左括号和一个右括号，求每次操作导致匹配数变更的括号数量。
## 思路
可以发现，所有改变匹配的括号对中，必有一个在 $[l+1,r]$ 中，一个不在 $[l+1,r]$。如果都不在区间内，就是在已匹配括号的里面加上一对括号，一定没有影响；都在区间内就是在当前括号对外面加上一对括号，也没有影响。所以，我们得出答案为 $[l+1,r]$ 区间内未匹配的左括号数就是最大后缀和，未匹配的右括号数就是最小前缀和的相反数。因为需要插入，与未匹配的右括号数的和的两倍。不妨设左括号为 $-1$，那么未匹配的左括号数就是最大后缀和，未匹配的右括号数就是最小前缀和的相反数。因为需要插入，所以使用平衡树维护。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, l, r, tot, root;
mt19937 rd(time(0));
struct Treap{
	struct node{
		int val, ls, rs, data, min_sum_l, max_sum_r, sum, sz;
	}tr[400005];
	void push_up(int id){
		tr[id].sum = tr[tr[id].ls].sum + tr[id].val + tr[tr[id].rs].sum;
		tr[id].sz = tr[tr[id].ls].sz + 1 + tr[tr[id].rs].sz;
	 	tr[id].min_sum_l = min({tr[tr[id].ls].min_sum_l, tr[tr[id].ls].sum + tr[id].val, tr[tr[id].ls].sum + tr[id].val + tr[tr[id].rs].min_sum_l});
	 	tr[id].max_sum_r = max({tr[tr[id].rs].max_sum_r, tr[tr[id].rs].sum + tr[id].val, tr[tr[id].rs].sum + tr[id].val + tr[tr[id].ls].max_sum_r});
	}
	pair<int, int> split(int x, int k){
		if(!x) return {0, 0};
		if(tr[tr[x].ls].sz < k){
			auto [u, v] = split(tr[x].rs, k - tr[tr[x].ls].sz - 1);
			tr[x].rs = u;
			push_up(x);
			return {x, v};
		}
		else{
			auto [u, v] = split(tr[x].ls, k);
			tr[x].ls = v;
			push_up(x);
			return {u, x};
		}
	}
	int merge(int l, int r){
		if(!l || !r) return l | r;
		if(tr[l].data < tr[r].data){
			tr[l].rs = merge(tr[l].rs, r);
			push_up(l);
			return l;
		}
		else{
			tr[r].ls = merge(l, tr[r].ls);
			push_up(r);
			return r;
		}
	}
	void insert(int x, int k){
		auto [l, r] = split(root, x);
		tr[++tot] = {k, 0, 0, (int)rd(), min(k, 0), max(k, 0), k, 1};
		root = merge(merge(l, tot), r);
	}
	int query_max_sum_r(int l, int r){
		auto [L, midr] = split(root, l - 1);
		auto [mid, R] = split(midr, r - l + 1);
		int ans = tr[mid].max_sum_r;
		root = merge(merge(L, mid), R);
		return ans;
	}
	int query_min_sum_l(int l, int r){
		auto [L, midr] = split(root, l - 1);
		auto [mid, R] = split(midr, r - l + 1);
		int ans = -tr[mid].min_sum_l;
		root = merge(merge(L, mid), R);
		return ans;
	}
}tr;
int main(){
    cin.tie(0) -> sync_with_stdio(0);
	cin >> n;
	while(n--){
		cin >> l >> r;
		int ans = 0;
		if(r > l) ans += tr.query_max_sum_r(l + 1, r);
		if(r > l) ans += tr.query_min_sum_l(l + 1, r);
		cout << ans * 2 << "\n";
		tr.insert(l, 1);
		tr.insert(r + 1, -1);
	}
	return 0;
}
```

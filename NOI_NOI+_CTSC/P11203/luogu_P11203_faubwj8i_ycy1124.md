### 题意
有 $n$ 个顾客，每个顾客将会在 $l_i \sim r_i$ 的时间进入餐厅用餐。当被感染的顾客和一个未被感染的顾客同时用餐的总时间大于等于 $x_i$，那么这个未被感染的顾客就会被感染。有 $q$ 次询问，每次给定一个初始被感染的顾客 $p_i$ 和传染性 $x_i$，询问最终会有多少名顾客被感染。
### 思路
首先观察性质，餐厅内存在被感染的顾客的时间一定是一段连续的区间，因为感染者出去之后就不会再进来了，同时餐厅内也不会再诞生新的感染者。我们设这段区间为 $L\sim R$。不难发现，这个 $L$ 就是第一个感染者进入的时间，考虑当我们求出这段区间后，此时我们就可以用树状数组快速求出有多少个人会被感染。

考虑这个区间怎么求，我们发现，当我们的 $L$ 已定，此时 $R$ 会随着 $x_i$ 的减小而增大。那么，当我们按 $R$ 从小到大排序后，我们每次拓展 $R$ 选择感染的人一定会是后面的人当中 $L$ 最小的那一个。（因为此时我们对 $x_i$ 的限制最松。）考虑这个为什么是对的，如果我们能选择我们此时拓展到的这个人前面的人，那么我们选择当前这个人能拓展到的 $R$ 更优。如果我们能拓展到后面的人，我们先拓展到这个人之后也一定可以继续拓展到后面的那个人。

此时我们向后拓展的路径就可以用倍增优化了。我们可以求出像这样拓展 $2^i$ 次方次后会拓展到哪一个人和这样拓展能接受的最大的 $x$，查询时从大到小枚举 $2^i$ 如果 $x_i$ 小于等于这个最大能拓展的 $x$ 就拓展即可找到最终感染者集合中 $r_i$ 最大的人。

最后考虑怎么求答案，对于所有最终被感染的人，他的 $r_i$ 一定会小于 $R$。（否则我们的 $R$ 与定义不符）此时只需要一个节点的 $r_i - l_i \ge x_i$ 并且 $r_i \ge L + x_i$ 即可。对于这一个，我们可以将询问离线按照 $x_i$ 从大到小排序后依次加入满足 $r_i - l_i \ge x_i$ 的人然后用树状数组求满足条件的 $r_i$ 即可。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N (100000 << 1) + 39
using namespace std;

int n, q, tmp, fa[N][20], mi[N][20], book[N], ans[N], c[N], idx, mmp[N];

map <int, int> mp;

set <int> s;

struct Node {
	int l, r, id;
} a[N], aa[N];

struct problem {
	int p, x, id;
} b[N];

inline bool cmp (Node x1, Node x2) {
	return x1.r < x2.r;
}

inline bool cmp1 (problem x1, problem x2) {
	return x1.x > x2.x;
}

inline bool cmp2 (Node x1, Node x2) {
	return (x1.r - x1.l) > (x2.r - x2.l);
}

inline int lowbit (int x) {
	return x & -x;
}

inline void Push_Date (int x) {
	
	while (x <= idx) {
		c[x] ++;
		x += lowbit(x);
	}
}

inline int Get_Ans (int x) {
	
	int Ans = 0;
	
	while (x) {
		Ans += c[x];
		x -= lowbit(x);
	}
	
	return Ans;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	
	for (int i = 1; i <= n; i ++) {
		cin >> a[i].l >> a[i].r;
		aa[i].l = a[i].l, aa[i].r = a[i].r, a[i].id = i;
		s.insert(a[i].l), s.insert(a[i].r);
	}
	
	for(auto it : s){
		mp[it] = ++ idx;
		mmp[idx] = it;
	}
	
	tmp = n;
	sort (a + 1, a + n + 1, cmp);
	sort (aa + 1, aa + n + 1, cmp2);
	
	for (int i = 1; i <= n; i ++) {
		book[a[i].id] = i;
	}
	
	for (int i = n; i >= 1; i --) {
		
		if(i != n && a[i + 1].l < a[tmp].l) {//找到后面 l 最小的人
			tmp = i + 1;
		}
		
		fa[i][0] = tmp, mi[i][0] = (tmp == i ? 0 : a[i].r - a[tmp].l);
		
		for (int j = 1; j < 20; j ++) {
			fa[i][j] = fa[fa[i][j - 1]][j - 1];
			mi[i][j] = min(mi[i][j - 1], mi[fa[i][j - 1]][j - 1]);//倍增，注意这里是取min，因为x越小限制越紧。
		}
	
	}
	
	cin >> q;
	
	for (int i = 1; i <= q; i ++) {
		cin >> b[i].p >> b[i].x;
		b[i].id = i;
	}
	
	sort(b + 1, b + q + 1, cmp1);//按x从大到小排序。
	tmp = 1;
	
	for (int i = 1; i <= q; i ++) {
		
		while (tmp <= n && (aa[tmp].r - aa[tmp].l) >= b[i].x) {
			Push_Date(mp[aa[tmp].r]);
			tmp ++;
		}//加入r-l>=x_i的r
		
		int u = book[b[i].p];
		
		if (a[u].r - a[u].l < b[i].x) {//注意特判传染不了的。
			ans[b[i].id] = 1;
			continue;
		}
		
		auto it = s.lower_bound (a[u].l + b[i].x);
		it --;
		int uu = u;
		
		for (int j = 19; j >= 0; j --) {
			if (mi[uu][j] >= b[i].x) {
				uu = fa[uu][j];
			}
		}
		
		ans[b[i].id] = Get_Ans(mp[a[uu].r]) - Get_Ans(mp[*it]);//树状数组查询合法r的数量。
	
	}
	
	for (int i = 1; i <= q; i ++) {
		cout << ans[i] << '\n';
	}
	
	return 0;
}
```
[AC 记录。](https://www.luogu.com.cn/record/238140874)

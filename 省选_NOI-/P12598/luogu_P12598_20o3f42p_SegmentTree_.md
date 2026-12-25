发现题目要维护的信息比较神秘，考虑莫队。  
设 $c1_i$ 表示 $i$ 的出现次数，$c2_i$ 表示有多少个数出现了 $i$ 次，题目要求的就是 $c1_{a_i}\times c2_{c1_{a_i}}$ 的最大值。  
在莫队移动的时候维护这三个东西，前两个是简单的，第三个在 $c1$ 和 $c2$ 有修改时都修改一下，转化成维护一个集合，支持插入或删除一个数，查询最大值。如果用权值线段树的话复杂度是根号带个 $\log$，应该过不了（吧）。因为答案小于等于 $n$，所以可以用值域分块。  
具体的，把答案的值域分成根号个块，维护每个块内的数出现了多少次和每个数出现了多少次，修改时显然是 $O(1)$ 的。查询时，先从后往前枚举答案在哪个块，再枚举答案是块里的哪个数，一次查询是 $O(\sqrt{n})$ 的。  
我写代码的时候为了方便把 $c2$ 初始化了一下。  
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 2e5+5;
namespace tianyu{
	const int B = 450, TB = (N - 1) / B + 3;
	int n, m, bt;
	int a[N], bel[N], br[TB], bl[TB];
	bool vis[N];
	struct que{
		int l, r, id;
	}q[N];
	int ans[N];
	int c1[N], c2[N];
	int cnt1[TB], cnt2[N];
	void add(int x){
		++cnt1[bel[x]];
		++cnt2[x];
	}
	void del(int x){
		--cnt1[bel[x]];
		--cnt2[x];
	}
	void add1(int x){
		del(c1[x] * c2[c1[x]]);
		--c2[c1[x]];
		add(c1[x] * c2[c1[x]]);
		++c1[x];
		del(c1[x] * c2[c1[x]]);
		++c2[c1[x]];
		add(c1[x] * c2[c1[x]]);
	}
	void del1(int x){
		del(c1[x] * c2[c1[x]]);
		--c2[c1[x]];
		add(c1[x] * c2[c1[x]]);
		--c1[x];
		del(c1[x] * c2[c1[x]]);
		++c2[c1[x]];
		add(c1[x] * c2[c1[x]]);
	}
	int query(){
		for (int i = bt;i >= 1;i--){
			if (cnt1[i]){
				for (int j = br[i];j >= bl[i];j--){
					if (cnt2[j]){
						return j;
					}
				}
			}
		}
		return -1;
	}
	void awa(){
		cin >> n >> m;
		for (int i = 1;i <= n;i++){
			cin >> a[i];
			bel[i] = (i - 1) / B + 1;
			if (!vis[a[i]]){
				vis[a[i]] = 1;
				++c2[0];
				add(0);
			}
		}
		bt = bel[n];
		for (int i = 1;i <= bt;i++) bl[i] = (i - 1) * B + 1, br[i] = i * B;
		br[bt] = n;
		for (int i = 1;i <= m;i++){
			cin >> q[i].l >> q[i].r;
			q[i].id = i;
		}
		sort(q + 1, q + 1 + m, [](que a, que b){
			return bel[a.l] != bel[b.l] ? a.l < b.l : (bel[a.l] & 1 ? a.r < b.r : a.r > b.r);
		});
		for (int i = 1, l = 1, r = 0;i <= m;i++){
			int ql = q[i].l, qr = q[i].r;
			while (l > ql) add1(a[--l]);
			while (r < qr) add1(a[++r]);
			while (l < ql) del1(a[l++]);
			while (r > qr) del1(a[r--]);
			ans[q[i].id] = query();
		}
		for (int i = 1;i <= m;i++) cout << ans[i] << '\n';
	}
}
signed main(){
	int T = 1;
	while (T--) tianyu::awa();
	return 0;
}
```

省流：昨天排序写的太不优雅 T 飞了，然后没事找抽写归并，写了 7KB+ 还写假了，今天一改轻松通过。

最喜欢的一集捏。

发现一个很难做的事情是，线段树上的区间长度是不同的，然后就导致增量完全不同难以维护。

所以我们要想一个办法让增量大致相同。剩下的就是分块经典题——教主的魔法（保证块内有序，整块二分，散块暴力查~~不过没做过这题应该不会来写 Ynoi 吧~~）。

一个很好的办法是，按照线段树上区间长度，把等长的区间放一起，这样除了边上的区间，中间的区间增量其实是一样的。

然后问题在于线段树上会有多少种不同长度的区间。

观察发现，显然长度为奇数的区间会分裂成一短一长两个区间，长的那个区间仍为奇数，往下分还会分出来长 $1$ 的区间，短的区间长度都是相等的。于是只有 $O(\log n)$ 种长度，那么对每种长度进行分块就可以了。

威廉会告诉我们，千万不要逞强（真的不要写归并）。所以若块长为 $B$，修改操作散块需要 `sort`，复杂度 $O(\dfrac{n}{B}+B \log B)$，查询操作是 $O(\dfrac{n}{B}+B)$ 的，外面套个 $log$，总复杂度 $O(m \log n (\dfrac{n}{B}+B log B))$，看起来好像不太能过，但是仔细分析可以发现外面的 $\log$ 跑不满一点，不可能每种区间都有 $O(n)$ 个（实际上线段树一共只有 $O(n)$ 个区间），所以可以通过（实测也确实过了）。

然后有个小问题是区间不连续，预处理的时候扫一遍赋值就可以了。

具体地，对每种区间开一个分块的结构体，内部用 `vector+pair` 存区间，然后对区间编号进行分块。可以看代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, m;
int mp[100005], cnt;
struct node{
	int id, val;
};
inline int uni(int l, int r, int L, int R){
	return max(0ll, min(R, r) - max(L, l) + 1);
}
struct blo{
	vector< pair<int, int> > vec;
	int bel[100005], lzy[2005], kl[2005], kr[2005], n, kc, ks, len;
	node a[100005], tmp[2005], ttmp[2005];
	void ini(){
		n = vec.size();
		kc = sqrt(n), ks = (n + kc - 1) / kc;
		for (int i = 1; i <= ks; i++){
			kl[i] = kr[i - 1] + 1;
			kr[i] = kl[i] + kc - 1;
		}
		kr[ks] = n;
		for (int i = 1; i <= n; i++){
			a[i].id = i;
			a[i].val = 0;
		}
		for (int i = 1; i <= ks; i++){
			for (int j = kl[i]; j <= kr[i]; j++)
				for (int k = vec[j - 1].first; k <= vec[j - 1].second; k++){
					bel[k] = i;
				}
		}
		for (int i = 1; i <= 100000; i++)
			if (!bel[i]){
				bel[i] = bel[i - 1];
			}
		for (int i = 99999; i; i--){
			if (!bel[i]){
				bel[i] = bel[i + 1];
			}
		}
	}
	void pdn(int u){
		for (int i = kl[u]; i <= kr[u]; i++)
			a[i].val += lzy[u];
		lzy[u] = 0;
	}
	void updb(int u, int l, int r, int x){
		pdn(u);
		for (int i = kl[u]; i <= kr[u]; i++)
			a[i].val += x * uni(l, r, vec[a[i].id - 1].first, vec[a[i].id - 1].second);
		sort(a + kl[u], a + kr[u] + 1, [](node x, node y){return x.val < y.val;});
	}
	void upd(int l, int r, int x, int k){
		if (bel[l] == bel[r]){
			updb(bel[l], l, r, x);
			return;
		}else{
			int bl = bel[l], br = bel[r];
			for (int i = bl; i <= br; i++){
				if (l <= vec[kl[i] - 1].first && vec[kr[i] - 1].second <= r)
					lzy[i] += x * k;
				else
					updb(i, l, r, x);
			}
		}
	}
	int qry(int l, int r, int k){
		if (bel[l] == bel[r]){
			pdn(bel[l]);
			int res = 0;
			for (int i = kl[bel[l]]; i <= kr[bel[l]]; i++){
				if (l <= vec[a[i].id - 1].first && vec[a[i].id - 1].second <= r)
					if (a[i].val <= k)
						++res;
			}
			return res;
		}else{
			int bl = bel[l], br = bel[r], res = 0;
			for (int i = bl; i <= br; i++){
				if (l <= vec[kl[i] - 1].first && vec[kr[i] - 1].second <= r){
					int L = kl[i], R = kr[i], ans = L - 1;
					while (L <= R){
						int mid = (L + R) >> 1;
						if (a[mid].val + lzy[i] <= k)
							ans = mid, L = mid + 1;
						else
							R = mid - 1;
					} 
					res += (ans - kl[i] + 1);
				}else{
					pdn(i);
					for (int j = kl[i]; j <= kr[i]; j++){
						if (l <= vec[a[j].id - 1].first && vec[a[j].id - 1].second <= r)
							if (a[j].val <= k)
								++res;
					}
				}
			}
			return res;
		}
	}
}a[38];
int mdep;
void build(int u, int l, int r, int dep){
	if (!mp[r - l + 1]){
		mp[r - l + 1] = ++cnt;
		a[cnt].len = r - l + 1; 
	}
	a[mp[r - l + 1]].vec.emplace_back(make_pair(l, r));
	if (l == r)
		return;
	int mid = (l + r) >> 1;
	build(u << 1, l, mid, dep + 1);
	build(u << 1 | 1, mid + 1, r, dep + 1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m;
	build(1, 1, n, 1);
	for (int i = 1; i <= cnt; i++)
		a[i].ini();
	while (m--){
		int op;
		cin >> op;
		if (op == 1){
			int l, r, x;
			cin >> l >> r >> x;
			for (int i = 1; i <= cnt; i++)
				a[i].upd(l, r, x, a[i].len);
		}else{
			int l, r, x, res = 0;
			cin >> l >> r >> x;
			for (int i = 1; i <= cnt; i++){
				int lres = res;
				res += a[i].qry(l, r, x);
			}
			cout << res << "\n";
		}
	}
	return 0;
}
```

## 后记

这段时间一直感受到神秘的力量在迫使自己为了身边的所有人透支精力，身体状况越来越差，在做好劳累过度而死的准备之后，机缘巧合下看了末日三问。

不得不说是一个很耐人寻味的巧合吧。

总之是，看完之后很受震撼，对珂朵莉也有了喜欢和羡慕的复杂情绪。似乎也有了一点爱自己的希望。

或许来不及了，但是，做点什么吧。

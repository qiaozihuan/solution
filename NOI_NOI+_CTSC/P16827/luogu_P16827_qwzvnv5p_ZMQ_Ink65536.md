### 解题思路

#### 朴素算法

直接枚举两个断点 $i$ 和 $j$（$1 \le i < j < |T|$），将 $T$ 划分为 $A=T[1..i],\ B=T[i+1..j],\ C=T[j+1..|T|]$，然后哈希 $S$ 的所有前缀和后缀判断每段是否合法，**注意哈希要使用 $10^{12}$ 以上的模数或者双哈希**，不然很容易冲突。这样做时间复杂度为 $O(|T|^2)$，无法接受。

对于当前 $T$，我们预处理两个数组用来存储：

- 所有合法的 $A$ 的结束位置 $i$，即 $T[1..i]$ 是某个 $S$ 的前缀或后缀。
- 所有合法的 $C$ 的起始位置 $i$，即 $T[i..|T|]$ 是某个 $S$ 的前缀或后缀。

这两个数组可以通过一次扫描得到，每次检查一个前缀或后缀是否在对应集合中，复杂度 $O(|T|)$。

#### 分类讨论

划分方案分为两种情况：

- **$B$ 是某个 $S$ 的前缀**。
- **$B$ 是某个 $S$ 的后缀**。

注意，如果 $B$ 同时满足前缀和后缀，则会被算两遍，需要去重。

#### 情况一 $B$ 为前缀

枚举中的每个 $A$ 的结束位置位置 $pl$。对于固定的 $p$，我们希望找到所有可能的 $B$ 的结束位置 $r$，使得 $B = T[p + 1..r]$ 是某个 $S$ 的前缀。由于前缀的性质，如果 $T[p + 1..r]$ 是前缀，那么对于任意 $r' \le r$，$T[p + 1..r']$ 也是前缀。因此，我们可以二分找到最大的 $R$，使得 $T[pl + 1..R]$ 是前缀。那么 $B$ 的结束位置 $r$ 可以是 $p + 1$ 到 $R$ 之间的任意位置。

对于每个这样的 $r$，$C$ 的起始位置为 $r + 1$，我们需要 $r + 1$ 在 `vs` 中。因此，对于固定的 $pl$，方案数就是所有合法的 $C$ 的起始位置中起始位置在 $[p + 2 , R + 1]$ 区间内的个数（注意 $C$ 非空，所以起始位置至少为 $pl + 2$）。我们可以用二分快速统计。

同时，我们记录对于这个 $p$，它已经与所有 $C$ 起始位置在 $[p + 2 , R + 1]$ 的 $C$ 配对过了。为了避免后续重复计算，当我们在情况二中以 $C$ 的视角枚举时，不能再使用这个 $p$。因此，我们将 $pl$ 存下来，表示当 $C$ 的起始位置 $\ge R + 1$ 时，这个 $p$ 不应该在后缀时再使用。

#### 情况二 $B$ 为后缀

为了避免与情况一重复，我们只计算那些 $B$ **仅是后缀**（即不是前缀）的划分。为此，我们需要在计算时屏蔽已经被情况一使用过的 $A$。

后缀拥有和前缀相同的性质，因此使用二分哈希同样可以维护，我们需要解决的问题转变为去掉所有重复的答案。

对于每个可行的 $l$，$A$ 的结束位置为 $l - 1$，我们需要 $l - 1$ 在所有合法的 $A$ 的结束位置中，并且 $l - 1$ 没有被情况一使用。因此，我们需要查询所有满足 $l - 1 \in [L - 1 , p - 2]$ 且未被禁用的 $A$ 结束位置个数。

我们发现这个维护是一个单点改，区间查的情况，所以可以直接使用线段树维护。

初始时，将所有合法的 $A$ 的结束位置中的位置插入线段树。在枚举 $C$ 起始位置的过程中，每当处理到一个新的 $C$ 起始位置，我们就将记录过的配对位置中对应的 $A$ 结束位置从线段树中删除。然后，查询线段树中区间 $[L - 1 , pl - 1]$ 内有多少个位置，即为当前 $C$ 起始位置对应的方案数。

#### 复杂度分析

- 预处理 $S$ 的前缀和后缀哈希：$O(L_1)$。
- 对于每个 $T$：
  - 计算哈希数组和预处理：$O(|T|)$。
  - 情况一，每次二分 $O(\log |T|)$，统计方案 $O(\log |T|)$，总 $O(|T| \log |T|)$。
  - 情况二，每次二分 $O(\log |T|)$，线段树操作 $O(\log |T|)$，总 $O(|T| \log |T|)$。
- 总体复杂度：$O(L_1 + \sum T_i \log T_i)$，可以通过本题。

### 参考代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int bs = 137 , mod1 = 105110107 , mod2 = 1145142023;
int n , m , hsh1[500005] , hsh2[500005] , ln , pl , l , r , mid , anss , ans;
string s , t;
map<int , bool> qz[500005] , hz[500005];
vector<int> vp , vs , cnt[500005];
struct node
{
	int l , r , tag;
};
struct xds
{
	node tree[2000005];
	inline void build(int p , int l , int r)
	{
		tree[p].l = l;
		tree[p].r = r;
		if(l == r)
		{
			tree[p].tag = 0;
			return;
		}
		int mid = (l + r) / 2;
		build(p * 2 , l , mid);
		build(p * 2 + 1 , mid + 1 , r);
		tree[p].tag = tree[p * 2].tag + tree[p * 2 + 1].tag;
		return;
	}
	inline void upd(int p , int l , int k)
	{
		if(tree[p].l == tree[p].r)
		{
			tree[p].tag += k;
			return;
		}
		if(tree[p * 2].r >= l)
		{
			upd(p * 2 , l , k);
		}
		else
		{
			upd(p * 2 + 1 , l , k);
		}
		tree[p].tag = tree[p * 2].tag + tree[p * 2 + 1].tag;
		return;
	}
	inline int query(int p , int l , int r)
	{
		if(l > r)
		{
			return 0;
		}
		if(l <= tree[p].l && tree[p].r <= r)
		{
			return tree[p].tag;
		}
		int cnt = 0;
		if(tree[p * 2].r >= l)
		{
			cnt += query(p * 2 , l , r);
		}
		if(tree[p * 2 + 1].l <= r)
		{
			cnt += query(p * 2 + 1 , l , r);
		}
		return cnt;
	}
}xds;
inline int ksm(int a , int b , int mod)
{
	int cnt = 1;
	while(b)
	{
		if(b & 1)
		{
			cnt = cnt * a % mod;
		}
		a = a * a % mod;
		b /= 2;
	}
	return cnt;
}
inline int get(int l , int r)
{
	return ((hsh2[r] - hsh2[l - 1] * ksm(bs , r - l + 1 , mod2) % mod2) + mod2) % mod2 * 1000000000 + ((hsh1[r] - hsh1[l - 1] * ksm(bs , r - l + 1 , mod1) % mod1) + mod1) % mod1;
}
inline void cl(int p)
{
	if(p == vs.size() - 1)
	{
		for(int i = ln ; i >= vs[p] ; i--)
		{
			for(int j = 0 ; j < cnt[i].size() ; j++)
			{
				xds.upd(1 , cnt[i][j] , -1);
			}
		}
		return;
	}
	for(int i = vs[p + 1] - 1 ; i >= vs[p] ; i--)
	{
		for(int j = 0 ; j < cnt[i].size() ; j++)
		{
			xds.upd(1 , cnt[i][j] , -1);
		}
	}
	return;
}
signed main()
{
	ios::sync_with_stdio(0);
	ios_base::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	while(n--)
	{
		cin >> s;
		hsh1[0] = hsh2[0] = 0;
		for(int i = 1 ; i <= s.size() ; i++)
		{
			hsh1[i] = (hsh1[i - 1] * bs + s[i - 1]) % mod1;
			hsh2[i] = (hsh2[i - 1] * bs + s[i - 1]) % mod2;
			qz[i][hsh2[i] * 1000000000 + hsh1[i]] = 1;
		}
		for(int i = s.size() ; i >= 1 ; i--)
		{
			ln = s.size() - i + 1;
			hz[ln][((hsh2[s.size()] - hsh2[i - 1] * ksm(bs , ln , mod2) % mod2) + mod2) % mod2 * 1000000000 + ((hsh1[s.size()] - hsh1[i - 1] * ksm(bs , ln , mod1) % mod1) + mod1) % mod1] = 1;
		}
	}
	while(m--)
	{
		cin >> t;
		ln = t.size();
		hsh1[0] = hsh2[0] = 0;
		for(int i = 1 ; i <= ln ; i++)
		{
			hsh1[i] = (hsh1[i - 1] * bs + t[i - 1]) % mod1;
			hsh2[i] = (hsh2[i - 1] * bs + t[i - 1]) % mod2;
		}
		vp.clear();
		vs.clear();
		for(int i = 0 ; i <= ln ; i++)
		{
			cnt[i].clear();
		}
		for(int i = 1 ; i <= ln ; i++)
		{
			if(qz[i].find(get(1 , i)) != qz[i].end() || hz[i].find(get(1 , i)) != hz[i].end())
			{
				vp.push_back(i);
			}
		}
		for(int i = 1 ; i <= ln ; i++)
		{
			if(qz[ln - i + 1].find(get(i , ln)) != qz[ln - i + 1].end() || hz[ln - i + 1].find(get(i , ln)) != hz[ln - i + 1].end())
			{
				vs.push_back(i);
			}
		}
		xds.build(1 , 1 , ln);
		ans = 0;
		for(int j = 0 ; j < vp.size() ; j++)
		{
			pl = vp[j];
			l = pl + 1;
			r = ln;
			anss = pl;
			while(l <= r)
			{
				mid = (l + r) / 2;
				if(qz[mid - pl].find(get(pl + 1 , mid)) != qz[mid - pl].end())
				{
					anss = mid;
					l = mid + 1;
				}
				else
				{
					r = mid - 1;
				}
			}
			ans += (upper_bound(vs.begin() , vs.end() , min(anss + 1 , ln)) - vs.begin()) - (upper_bound(vs.begin() , vs.end() , pl + 1) - vs.begin());
			cnt[min(anss + 1 , ln)].push_back(pl);
			xds.upd(1 , pl , 1);
		}
		for(int j = vs.size() - 1 ; j >= 0 ; j--)
		{
			cl(j);
			pl = vs[j];
			l = 1;
			r = pl - 1;
			anss = pl;
			while(l <= r)
			{
				mid = (l + r) / 2;
				if(hz[pl - mid].find(get(mid , pl - 1)) != hz[pl - mid].end())
				{
					anss = mid;
					r = mid - 1;
				}
				else
				{
					l = mid + 1;
				}
			}
			ans += xds.query(1 , max(anss - 1 , 1ll) , pl - 1);
		}
		cout << ans << '\n';
	}
	return 0;
}
```

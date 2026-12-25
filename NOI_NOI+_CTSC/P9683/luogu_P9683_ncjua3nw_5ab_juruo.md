由于交互库自适应，所以先考虑如何覆盖线段树上所有节点。

性质 1：每一次线段树询问最多问到两个同一层的点；

性质 2：当询问有点在最左侧/最右侧时，该次询问最多只能问到一个同一层的点。

考虑最下面一层，共有 $2^k$ 个节点，除去根节点左边和右边共有 $2k$ 个节点，所以至少需要进行 $(2^k-2k)/2+2k+1=2^{k-1}+k+1$ 次询问，来覆盖所有线段树上的节点。

考虑递归构造，当 $k=1$ 时，只能每个节点问一次。假设我们找到了 $k-1$ 的询问集合，将两个这样的集合合并成 $k$ 时，要将中间的询问尽可能合并，可以省掉 $k$ 次询问。这样使用的区间数满足 $c_1=3,c_n=2c_{n-1}-n$，解得 $c_n=2^{n-1}+n+1$ 即为下界，满足要求。

然后注意几个事情：

1. 合并的时候最上面两个要交换，否则会让两边的根节点的询问连起来，这是不合法的；
2. 要注意询问的顺序，如果一次询问异常了需要定位到具体的节点。可以证明，按照覆盖节点个数倒序排序，直接枚举就是对的；
3. 注意汇报答案不算询问，所以只剩下一个点时可以直接汇报，少一次询问。

```cpp
const int max_k = 14, max_n = (1 << max_k);

struct rg
{
	int l, r, cnt;
	rg() { }
	rg(int _l, int _r, int _c) : l(_l), r(_r), cnt(_c) { }
};
int pl, pr;

void grc(int l, int r, vector<rg>& ls, vector<rg>& ms, vector<rg>& rs)
{
	if (l == r)
		return;
	if (r - l == 1)
	{
		ls.emplace_back(l, l, 1);
		rs.emplace_back(r, r, 1);
		return;
	}
	int mid = (l + r) >> 1;
	
	vector<rg> tl, tr;
	grc(l, mid, ls, ms, tl);
	grc(mid + 1, r, tr, ms, rs);
	
	ls.emplace_back(l, tr.rbegin()->r, tr.rbegin()->cnt + 1);
	rs.emplace_back(tl.rbegin()->l, r, tl.rbegin()->cnt + 1);
	
	for (int i = 0; i < tl.size() - 1; i++)
		ms.emplace_back(tl[i].l, tr[i].r, tl[i].cnt + tr[i].cnt);
}

bool qrd(int L, int R, int l, int r)
{
	if (L <= l && r <= R)
	{
		if (query(l, r))
		{
			pl = l, pr = r;
			return true;
		}
		return false;
	}
	int mid = (l + r) >> 1;
	
	if (L <= mid && qrd(L, R, l, mid))
		return true;
	return mid < R && qrd(L, R, mid + 1, r);
}

bool isinit = false;
vector<rg> m;
void init(int n)
{
	vector<rg> l, r;
	grc(1, n, l, m, r);
	m.insert(m.end(), l.begin(), l.end());
	m.insert(m.end(), r.begin(), r.end());
	
	sort(m.begin(), m.end(), [](const rg& a, const rg& b) {
		return a.cnt > b.cnt;
	});
}

pair<int, int> solve(int k)
{
	int n = 1 << k;
	
	if (!isinit)
	{
		init(n);
		isinit = true;
	}
	
	for (auto& q : m)
		if (query(q.l, q.r))
		{
			if (q.cnt == 1)
				pl = q.l, pr = q.r;
			else
				qrd(q.l, q.r, 1, n);
			return make_pair(pl, pr);
		}
	pl = 1, pr = n;
	return make_pair(pl, pr);
}
```

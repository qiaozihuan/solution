题解区咋全是李超树，来个线性解法。

$$
\max\limits_{r=l}^n \sum\limits_{i=1}^{10^6} \sum\limits_{j=l}^r f(i,a_j) = \max\limits_{r=l}^n  \sum\limits_{j=l}^r \sum\limits_{i=1}^{10^6} f(i,a_j)
$$
然后考虑转化 $f(x,y)$
$$
p(y)=\sum\limits_{i=1}^{10^6} f(i,y) =\phi(y)\cdot u -\sum\limits_{x|y}x\cdot y
$$
其中，$\phi(y)$， $s(y)=\sum\limits_{x|y}x\cdot y$ 是常数，可以预处理得到。

以下其它题解都用李超树做了，下面给出一个凸包做法。

考虑以上得到了 $n$ 个一次函数 $p(a_i)$，对这 $n$ 个函数的 $k,b$ 分别做前缀和，记为 $g(x)$。
$$
g(x)=\sum\limits_{i=1}^x p(a_x) = (\sum_{i=1}^x \phi(a_i))\cdot u + (\sum s(a_i))
$$
考虑对询问离线，然后从后往前做，$[l,r]$ 的得分即为 $g(r)-g(l-1)$，其中 $g(l-1)$ 是常数，所以实际要维护的就是最大的 $g(r)$。

发现上述前缀和中，$\phi(x)\geq 0$，所以 $g(x)$ 的斜率是递增的，所以可以维护一个凸包，然后再凸包上二分得到最大值。

具体来说，凸包中维护直线，每次向凸包中插入一条直线，考虑当前这个直线与凸包最后一条直线的交点。

- 若这个交点在最后一个顶点左侧，那么把当前直线放到栈顶。
- 否则说明栈顶的直线不产生贡献，弹栈。

然后在凸包上二分 $u$ 所在的线段，注意如果 $u$ 在顶点要特判取 $id$ 较小的。



```cpp
const int INF = 9e18;
const int N = 1e6 + 10;

struct line
{
	int k, b;
	int id;
	int operator()(int x) const
	{
		return k * x + b;
	}
} stk[N], s[N];
int top = 0;

struct slope
{
	void ins(line cur)
	{
		while (top >= 2 && (__int128)(stk[top].b - stk[top - 1].b) * (stk[top].k - cur.k) <= (__int128)(cur.b - stk[top].b) * (stk[top - 1].k - stk[top].k))
			top--;
		stk[++top] = cur;
	}

	pii get(int u)
	{
		int l = 1, r = top;
		while (l < r)
		{
			int mid = l + r >> 1;
			if ((stk[mid].b - stk[mid + 1].b) >= u * (stk[mid + 1].k - stk[mid].k))
				r = mid;
			else
				l = mid + 1;
		}
		if (stk[r](u) == stk[r + 1](u) && stk[r + 1].id < stk[r].id)
			r++;
		return {stk[r](u), stk[r].id};
	}
} tp;

int n, q;
int phi[N], sum[N];
pii st[N];
bool ntpr[N];
vector<int> pr;
int a[N];
vector<pii> qry[N];
pii res[N];

void init()//预处理
{
	phi[1] = 1;
	rep(i, 2, 1e6)
	{
		if (!ntpr[i])
		{
			pr.push_back(i);
			phi[i] = i - 1;
		}
		for (auto v : pr)
		{
			if (v * i > 1e6)
				break;
			ntpr[v * i] = true;
			if (i % v == 0)
			{
				phi[i * v] = phi[i] * v;
				break;
			}
			phi[i * v] = phi[i] * phi[v];
		}
	}
	rep(i, 1, 1e6)
	{
		for (int j = i; j <= 1e6; j += i)
			sum[j] += i;
	}
}

void solve()
{
	init();
	cin >> n >> q;
	rep(i, 1, n)
	{
		cin >> a[i];
		st[i].first = phi[a[i]] + st[i - 1].first;
		st[i].second = -sum[a[i]] * a[i] + st[i - 1].second;
		s[i] = {st[i].first, st[i].second, i};
	}
	rep(i, 1, q)
	{
		int x, v;
		cin >> v >> x;
		qry[x].push_back({v, i});
	}
	per(i, n, 1)
	{
		tp.ins(s[i]);
		for (auto [u, id] : qry[i])
		{
			int t = -(st[i - 1].first * u + st[i - 1].second);
			auto [val, pos] = tp.get(u);
			res[id] = {val + t, pos};
		}
	}
	rep(i, 1, q) cout << res[i].first << ' ' << res[i].second << endl;
}
```



特别注意，比较交点的时候乘法会炸 ``long long``，所以要开 ``__int128``。

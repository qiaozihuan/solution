不错的题！

如果只有 $1$ 步的操作，有一个显然的贪心：每一次要么直接跳到终点，要么跳到目前能够跳到的节点中，一次跳到的右端点最大的点。然后你发现这个之和当前点有关，可以预处理！所以倍增即可。我们 $f_{i,x}$ 代表从 $x$ 开始跳 $2^i$ 步能跳到的最远点。至于转移，注意到 $[x,f_{i,x}]$ 的所有节点都可以跳到，所以你求 $\max f_{i,[x,f_{i,x}]}$ 即可。注意到第一步优则后面一定不劣，所以这个最大值位置和 $v$ 的最大值位置等同，ST 表即可。

现在有了 $2$ 步的操作。我们延续之前的贪心：对于所有相同的步数，跳到覆盖的右端点最大的节点最优。

直接考虑倍增。等等，怎么倍增？

我们平常倍增的时候相当于把 $2^k$ 步的跳法砍一半。现在问题就是中间可能是一个 $2$ 步的大跳，你没法拆开。

所以我们要分讨一下中间是不是大跳。然后这样我们就需要一个辅助倍增数组表示跳 $2^k-1$ 步（$2^{k+1}=2^k+2^k=(2^k-1)+2+(2^k-1)$。当然这个转移就不需要 $2^k-2$ 步，依然分讨即可（$2^{k+1}-1=2^k+(2^k-1)=(2^k-1)+2^k$）。

同时我们考虑怎么跳最优，在没有 $w$ 的情况下我们直接注意到 $v_{\text{max}}$ 最优，现在我们有了 $w$，但我们不知道第一次跳是 $v$ 还是 $w$。所以我们 $v_{\text{max}},w_{\text{max}}$ 都试一遍就行。

至于询问，我们维护两个变量分别表示跳 $k$ 和 $k-1$ 步即可。注意特判最后一步，因为你是直接跳到最后，最优是 $v$（或 $w$）最大，而不是对应的 $\max$ 最大。时间复杂度 $O((n+q)\log n)$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/289923659)。

```cpp
#include <cstdio>
#include <vector>
#include <algorithm>

using namespace std;

int v[500005], w[500005];

int vmxpos[20][500005];
int wmxpos[20][500005];

int bl2[20][500005], blm1[20][500005];

vector<int> solve(vector<int> &_v, vector<int> &_w, vector<std::pair<int,int>> &q)
{
	int n = _v.size();
	for(int i=1;i<=n;i++)
	{
		v[i] = min(n + 1, i + _v[i-1]);
		w[i] = min(n + 1, i + _w[i-1]);
	}
	v[n+1] = w[n+1] = n+1;
	for(int i=1;i<=n+1;i++)
	{
		vmxpos[0][i] = i;
		wmxpos[0][i] = i;
		for(int j=1;(1<<j)<=i;j++)
		{
			vmxpos[j][i] = max(vmxpos[j-1][i], vmxpos[j-1][i-(1<<(j-1))], [](int x, int y) { return v[x] < v[y]; });
			wmxpos[j][i] = max(wmxpos[j-1][i], wmxpos[j-1][i-(1<<(j-1))], [](int x, int y) { return w[x] < w[y]; });
		}
	}
	auto qvmx = [](int l, int r)
	{
		int len = r - l + 1, llen = __lg(len), lllen = 1 << llen;
		return max(vmxpos[llen][l+lllen-1], vmxpos[llen][r], [](int x, int y) { return v[x] < v[y]; });
	};
	auto qwmx = [](int l, int r)
	{
		int len = r - l + 1, llen = __lg(len), lllen = 1 << llen;
		return max(wmxpos[llen][l+lllen-1], wmxpos[llen][r], [](int x, int y) { return w[x] < w[y]; });
	};
	for(int j=0;j<=18;j++)
	{
		for(int i=1;i<=n+1;i++)
		{
			if(i == n+1) bl2[j][i] = blm1[j][i] = n+1;
			else if(j == 0)
			{
				bl2[j][i] = v[i];
				blm1[j][i] = i;
			}
			else if(j == 1)
			{
				bl2[j][i] = max(v[qvmx(i, v[i])], w[i]);
				blm1[j][i] = v[i];
			}
			else
			{
				bl2[j][i] = max({bl2[j-1][qvmx(i, bl2[j-1][i])], bl2[j-1][qwmx(i, bl2[j-1][i])], blm1[j-1][qvmx(i, w[qwmx(i, blm1[j-1][i])])], blm1[j-1][qwmx(i, w[qwmx(i, blm1[j-1][i])])]});
				blm1[j][i] = max({bl2[j-1][qvmx(i, blm1[j-1][i])], bl2[j-1][qwmx(i, blm1[j-1][i])], blm1[j-1][qvmx(i, bl2[j-1][i])], blm1[j-1][qwmx(i, bl2[j-1][i])]});
			}
		}
	}
	vector<int> ans;
	for(auto [l, r] : q)
	{
		l++; r++;
		if(l == r)
		{
			ans.push_back(0);
			continue;
		}
		int x = l, y = 0;
		int cnt = 0;
		int minn = 0x3f3f3f3f;
		for(int i=18;i>=0;i--)
		{
			if(v[qvmx(l, x)] >= r) minn = min(minn, cnt + 1);
			if(w[qwmx(l, x)] >= r) minn = min(minn, cnt + 2);
			if(y && v[qvmx(l, y)] >= r) minn = min(minn, cnt);
			if(y && w[qwmx(l, y)] >= r) minn = min(minn, cnt + 1);
			int yk = max({bl2[i][qvmx(l, x)], bl2[i][qwmx(l, x)], y ? max(blm1[i][qvmx(l, w[qwmx(l, y)])], blm1[i][qwmx(l, w[qwmx(l, y)])]) : 0});
			if(yk >= r)
			{
				continue;
			}
			if(y == 0) y = blm1[i][l];
			else y = max({bl2[i][qvmx(i, y)], bl2[i][qwmx(i, y)], blm1[i][qvmx(i, x)], blm1[i][qwmx(i, x)]});
			x = yk;
			cnt += (1 << i);
		}
		ans.push_back(min(cnt + 1, minn));
	}
	return ans;
}

#ifndef ONLINE_JUDGE
int main()
{
	int n, m;
	scanf("%d", &n);
	vector<int> _v, _w;
	for(int i=1;i<=n;i++)
	{
		int x;
		scanf("%d", &x);
		_v.push_back(x);
	}
	for(int i=1;i<=n;i++)
	{
		int x;
		scanf("%d", &x);
		_w.push_back(x);
	}
	scanf("%d", &m);
	vector<pair<int, int>> q;
	for(int i=1;i<=m;i++)
	{
		int x, y;
		scanf("%d%d", &x, &y);
		q.push_back({x, y});
	}
	auto res = solve(_v, _w, q);
	for(int x : res)
	{
		printf("%d\n", x);
	}
	return 0;
}
#endif
```

:::

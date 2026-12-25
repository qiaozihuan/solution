考虑一个分治，处理 $(n+1)$ 个元素 $n$ 种数的情况。

找一个 $mid$，现在考虑 $L = [l, mid], R = [mid +1 ,R]$ 两个区间。

对每种数，问一下它在不在 $L$。

- 如果 $L$ 内部有 $(|L|-1)$ 种数，那要找的数就在左边，递归下去。
- 如果 $L$ 内部有 $|L|$ 种数，我们问一下这 $|L|$ 种数有没有在 $R$ 中出现的。
	- 有的话，这个两侧都出现的数就是答案了。
	- 否则，答案就会在右半边，递归下去。

如果取 $mid = \frac{l+r}{2}$ 的话，这样做其实是 $3n$ 次的。

考虑 DP，设 $\displaystyle f(n) = \min_{x = 1}^{n-1} \max\{n+f(x - 1), n+x, n+x+f(n-x)\}$。可以发现 $f(99)<260$。

考虑 $mid$ 直接取 $f(r-l)$ 的最优转移点就好了。

```cpp
#include <bits/stdc++.h>
using namespace std;

bool chiedi(vector<int> S, int x);

bool flag;
int f[100], g[100];

void init()
{
    memset(f, 0x3f, sizeof f);
    f[0] = f[1] = 0;
    for(int i = 2; i <= 99; i++)
    for(int j = 1; j < i; j++)
    {
        int val = max(i + f[j - 1], i + j + f[i - j]);
        if(val < f[i]) g[i] = j, f[i] = val;
    }
    // for(int i = 1; i <= 100; i++) cout << i << ' '<< g[i] << '\n';
    return;
}

int dep = 0;

int solve(int l, int r, vector<int> vec)
{
	if(r - l == 1) return vec[0];
	
	int mid = l + g[r - l] - 1;
	vector<int> L, R;
	for(int i = l; i <= r; i++)	
	{
		if(i <= mid) L.push_back(i);
		else R.push_back(i);
	}
	vector<int> l_vec, r_vec;
	for(auto p : vec)
		if(chiedi(L, p)) l_vec.push_back(p);
	if(l_vec.size() < (mid - l + 1)) return solve(l, mid, l_vec);
	else
	{
		int flag = -1;
		for(auto p : l_vec)
			if(chiedi(R, p)) {flag = p; break;}
		if(flag != -1) return flag;
		set<int> ss;
		for(auto p : vec) ss.insert(p);
		for(auto p : l_vec) ss.erase(p);
		for(auto p : ss) r_vec.push_back(p);
		return solve(mid + 1, r, r_vec);
	}
}

int delibera(int n)
{
	if(!flag) init(), flag = 1;
	vector<int> vs;
	for(int i = 0; i < n; i++) vs.push_back(i);
    return solve(0, n, vs);
}
```

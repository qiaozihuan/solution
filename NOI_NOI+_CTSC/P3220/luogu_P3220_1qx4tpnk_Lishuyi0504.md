## 题意转化
**核心观察**：NAND 是按位独立的逻辑运算（详细证明可以看其他题解），且它是完备的（可构造任意布尔函数）。因此，一个数 $X$ 能否被构造，只取决于 $N$ 个输入数每一位的取值模式。

因此，所有可构造的数必须满足：**模式相同的位取值相同**。反之，任意满足这一约束的数都能被构造出来。
## 思路
我们可以用 bitset 维护每一位的模式，然后把相同的模式的位压成一个状态放入线性基，最后将 $[l, r]$ 区间拆成 $[0, l - 1]$ 和 $[0, r]$ 两个区间，二分查找满足约束的数有多少个即可。
## 代码
总体时间复杂度 $O(\frac{nk^2}{\omega})$，空间复杂度 $O(kn)$。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 65, M = 1010;
ll bs[N], a[M];
int n, k, sz;
bitset<M> col[N];
void insert(ll x)
{
	for(int i = k; i >= 0; i --)
	{
		if((x >> i) & 1)
		{
			if(!bs[i])
			{
				bs[i] = x;
				return ;
			}
			x ^= bs[i];
		}
	}
}
void build()
{
	for(int i = 0; i <= k; i ++)
	{
		if(!bs[i]) continue;
		for(int j = i + 1; j <= k; j ++)
		{
			if((bs[j] >> i) & 1)
				bs[j] ^= bs[i];
		}
	} // 这里可以其实可以不写，因为列构建的向量不会有低位冲突
	for(int i = 0; i <= k; i ++)
		if(bs[i]) sz ++;
}
ll kth(ll x)
{
	ll res = 0, cnt = 0;
	for(int i = 0; i <= k; i ++)
	{
		if(bs[i])
		{
			if((x >> cnt) & 1)
				res ^= bs[i]; 
			cnt ++;
		}
	}
	return res;
} 
ll calc(ll x)
{
	if(x < 0) return 0;
	ll l = 0, r = (1LL << sz) - 1, ans = -1, mid;
	while(l <= r)
	{
		mid = l + r >> 1;
		if(kth(mid) <= x)
		{
			ans = mid;
			l = mid + 1;
		}else r = mid - 1;
	}
	return ans + 1;
}
int main()
{
	ll l, r;
	cin >> n >> k >> l >> r;
	-- k; // 变成最高位索引
	for(int i = 1; i <= n; i ++) 
		cin >> a[i];
	for (int i = 0; i <= k; i ++) 
	{
        for (int j = 1; j <= n; j ++) 
		{
            if ((a[j] >> i) & 1)
                col[i].set(j);
        }
    }
    for (int t = 0; t <= k; t ++) 
	{
        ll st = 0;
        for (int i = 0; i <= k; i ++) 
		{
            if(col[i] == col[t])
            	st |= (1LL << i);
        }
        insert(st);
    }
	build();
	cout << calc(r) - calc(l - 1) << '\n';
	return 0;
}
```

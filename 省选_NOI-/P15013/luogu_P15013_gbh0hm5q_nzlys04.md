:::info[写在前面]
~~调了 1.5h 的思维题~~

多测不清空，爆零两行泪。

个人认为非常好的题，整体思维链比较长，建议先自行思考，对题目解法有大概的猜想后再参考题解做法。
:::

## 理解题意，初步探索

首先可以发现 $k$ 可以非常的大，又联想每个点只有一条出边，可以知道实质上就是一堆点构成几个环或链。

每个点都有出边，且要跳 $n+k\ge n$ 个点，那么必然构成整体的环状结构。需要注意的是允许不在环上的节点指向环上。

情况看似复杂，需要细化分析。以下给出三个基本结论。

##### 结论 1: 在数组 $a$ 中没有出现过的点一定不在任意一个环上。

这很好理解。这种点没有入度，一定可以指向环上一点，在跳 $n+k$ 步后到达 $a_i$ 这个点。

因此，不在环上的点可以忽略，问题得到简化。

##### 结论 2: 环与环之间无交点，否则无解。

这也很好理解，一个点不能出度 / 入度大于 1，若有交点则违反定义。

于是我们可以先忽略必须走 $n+k$ 步的限制，先看做直接由 $i$ 到 $a_i$ 连边找到环：由结论一，我们只关注 $a$ 数组中出现的点，对于每个未访问的 $a_i$ 往后循环遍历整个“虚环”并记录长度。如果发现一个访问过的点，说明环有交，一定无解。

那对于这样的虚环如何构成真正的环呢？

## 猜想构造，证明结论

##### 结论 3: 每个环一定是由节点数相同的虚环构成的。

##### 结论 4: 每个虚环大小为

$$
\frac{L}{\gcd(L,(n+k)\bmod L)}
$$

这不难理解：每个点移动的长度模环长相等，环一定由若干个节点数相同的虚环拼接而成。

设原环长度为 $L$, 每个节点位移量为 $ d = (n+k)\bmod L $，
显然每个虚环的大小 $m$ 满足：$m$ 是满足 $m\times d \equiv 0 \pmod L$ 的最小正整数，可得 $m = \frac{L} {\gcd(L, d)}$。

##### 结论 $5$: $L$ 有解的条件：

$$
\forall r \mid g,\; r \mid (n+k) \;\Longrightarrow\; \exists r\; \gcd(\frac{n+k}{r},\, m) = 1
$$

对于虚环来说：从一个虚环的点出发，走 $n+k$ 步后，应该到达同一个虚环内的另一个点。

$r$ 是枚举的虚环的数量，它显然必须是总数量的因数，在虚环内部走 $\frac{n+k}{r}$ 步，要能遍历虚环的所有 $m$ 个点。这需要：

条件 1：$\frac{n+k}{r}$ 必须是整数 $\to r$ 要能整除 $n+k$。

条件 2： 在虚环内走 $\frac{n+k}{r}$ 步要能到达所有点 $\to \gcd\left(\frac{n+k}{r}, m\right) = 1$。

枚举 $r$ 校验即可，如果存在 $r$ 满足条件显然可以扩展到 $g$ 个虚环，于是做完了。注意本题时限卡的很紧，注意常数优化。

:::info[卡常小助手]
- 手写 $\gcd$
  ```cpp
  int gcd(int a, int b) {
    if(!a || !b) return a | b;
    unsigned shift = __builtin_ctz(a | b);
    a >>= __builtin_ctz(a);
    do {
        b >>= __builtin_ctz(b);
        if(a > b) swap(a, b);
        b -= a;
    } while(b);
    return a << shift;
  }
  ```
- 快速读写
  ```cpp
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  ```
- 判整除用乘除，避免模运算
- 枚举因数时只到 $\sqrt{n}$, 注意不要忘掉另一半因数。
:::
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5 + 5;
int a[N], l[N], p[N], st[N];
vector<int>d;
int gcd(int a, int b) {
    if(!a || !b) return a | b;
    unsigned shift = __builtin_ctz(a | b);
    a >>= __builtin_ctz(a);
    do {
        b >>= __builtin_ctz(b);
        if(a > b) swap(a, b);
        b -= a;
    } while(b);
    return a << shift;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin >> T;
	while(T--)
	{
		int n, k;
		int flg = 0;
		cin >> n >> k;
		int cnt = 0;
		for(int i=1; i<=n; ++i)p[i] = 0, l[i] = 0;
		for(int i=1; i<=n; ++i)cin >> a[i];
		for(int i=1; i<=n && !flg; ++i)
		{
      //只考虑在 a 数组中出现过的点一定在环上
      //flg:判断无解
			if(!p[a[i]])
			{	
				cnt++;
				int start = a[i];  
				int j = start;
				if(a[i] == i)
				{
					st[cnt]++;
                    p[j] = 1;
                    continue;
				}
				
				while(1)
                {
                    if(p[j]) {
                        if(j == start) break;
                        flg = 1;
                        break;
                    }
                    
                    ++st[cnt];
                    p[j] = 1;
                    j = a[j];
                    
                    if(j == start) {
                        if(!p[j]) {
                            st[cnt]++;
                            p[j] = 1;
                        }
                        break;
                    }
                }
			}
		}
		for(int i=1; i<=cnt; ++i)
		{
			++l[st[i]];
			if(st[i] != 1)d.push_back(st[i]);
			st[i] = 0;
		} //对于每种长度的环分别判断
		k += n;
		for(int s:d)
		{
			int gm = l[s];
			int is = 0;
			for(int g=1; g*g<=gm; ++g)
            //一定要这么写！不然会被卡掉
            {
                int q = gm / g;
                if(q * g != gm)continue;
                
                if(k / g * g == k)
                {
                    if(gcd(k / g, s) == 1)  
                    {
                        is = 1;
                        break;
                    }
                }
                if(k / q * q == k)
                {
                    if(gcd(k / q, s) == 1)  
                    {
                        is = 1;
                        break;
                    }
                }
            }
            if(!is) flg = 1;
		}
		d.clear();
		if(flg)cout << "No\n";
		else cout << "Yes\n";
	}
	return 0;
}
```

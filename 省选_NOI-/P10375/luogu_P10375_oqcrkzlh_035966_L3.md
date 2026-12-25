*双倍经验：[P8386](/problem/P8386)。*

很明显，（只有）以下序列是合法的：

- 形如 `s**...**s` 的序列（即首尾项相等的序列），一次即可删除；
- 由多个合法的短序列拼接而成的长序列，每次删除一个短序列即可。

因此，所有合法的序列都长这样：

```plain
a**...**ab**...**bc**...**c......z**...**z
```

------------

现在，假设我们有以下的序列：

```plain
a**...**ab**...**bc**...**c......z**...**
```

考虑一下，如果在它末尾添加一项，如何才能让它合法：

- 添加 `a` 后显然合法；
- 添加 `b` 后可以分两次删除 `a...a` 和 `b...b`，合法；
- 添加 `c` 后可以分三次删除 `a...a`、`b...b` 和 `c...c`，合法；
- ……

综上所述，（只有）添加 `abc...z` 中的某一个才能让它合法。

观察发现：

- 第一个 `a` 前没有项，合法；
- 第一个 `b` 前是 `a...a`，合法；
- 第一个 `c` 前是 `a...ab...b`，合法；
- ……

**也就是说，对于某项 `s`（可以在任意位置，不要求第一次出现），如果它前面的序列（前缀）合法，那么可以保证：只要在序列末尾再添加一个 `s`，就可以使整个序列合法。**

------------

那么可以 DP 了：设 $g_{i,j,0/1}$ 表示长度为 $i$，满足以上条件的项的种数（不是个数）为 $j$ 的不合法 / 合法序列个数。

```plain
           Original sequence:     aabacebacdecdbe*****...
     Whether prefix is valid:  (1)010100111001110*****...
         Positions after 1's:     ^ ^ ^  ^^^  ^^^*****...
  Terms extracted from those:     a b c  acd  dbe*****...

  O(n^2) DP: g[length][extracted-unique-count][last]
  -> length = 15
  -> extracted-unique-count = 5
  -> last = 0
```

至于转移，按照「在末尾添加一项」的思想列出方程即可。

最终的时间复杂度为 $O(n^2)$，空间复杂度为 $O(n^2)$ 或 $O(n)$。

**AC Code：**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int P=1e9+7;
long long g[3012][3012][2];
int main()
{
	int n,m;
	cin>>n>>m;
	memset(g,0,sizeof g);
	g[1][1][0]=m;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=i;j++)
		{
			if(g[i][j][0])
			{
				g[i+1][j][0]+=g[i][j][0]*(m-j);
				g[i+1][j][0]%=P;
				g[i+1][j][1]+=g[i][j][0]*j;
				g[i+1][j][1]%=P;
			}
			if(g[i][j][1])
			{
				g[i+1][j][1]+=g[i][j][1]*j;
				g[i+1][j][1]%=P;
				g[i+1][j+1][0]+=g[i][j][1]*(m-j);
				g[i+1][j+1][0]%=P;
			}
		}
	long long ans=0;
	for(int i=1;i<=n;i++)
		ans+=g[n][i][1],ans%=P;
	cout<<ans;
	return 0;
}
```

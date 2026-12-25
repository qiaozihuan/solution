清新概率 DP 题。
## 做法
文中 $a_i$ 是题目中的 $b_i$。

注意到汉堡是按照每个人喜好准备的。若第一个人拿对了汉堡，之后的所有人都不会出现自己喜欢的被拿走的情况。人们只有在没有自己喜欢汉堡的时候才会随机拿，所以**只有每种汉堡最后喜欢的人才可能拿不到自己喜欢的汉堡**。定义 $lst_i$ 表示喜欢第 $i$ 种汉堡的最后一个人。

定义 $f_i$ 表示第 $i$ 个人拿汉堡的时候没有自己喜欢汉堡的概率。答案为 $1-f_n$。考虑除了 $f_1=1$ 外其余 $i\ne lst_{a_i}$ 的 $f_i$ 一定都为 $0$。

只考虑 $f_{i}$ 的计算。第 $a_i$ 种汉堡在第 $i$ 个人之前拿完。那肯定是之前第 $j(j<i)$ 个人随机拿汉堡拿到汉堡 $a_i$ 了。首先 $j$ 随机拿汉堡的概率是 $f_j$，其次拿到第 $a_i$ 种汉堡的概率是 $[j,n]$ 中 $a_i$ 汉堡的数量除以 $n-j+1$。

$$
f_i=\sum_{j<i}f_{j}\times\frac{\sum_{t=j}^{n}[a_t=a_i]}{n-j+1}
$$

暴力维护可以做到 $O(mn^2)$。有意义的 $f_i$ 保证 $lst_{a_i}=i$，所以一共只有汉堡种类数 $O(m)$ 个。

这里有一个细节。$f_{lst_{a_{1}}}$ 只可能是 $0$。因为若第 $1$ 个人选择了 $a_1$ 后面所有人都不会随机选；若第一个人没选 $a_1$，那么第 $a_1$ 种汉堡就会多出来一个。即使出现有人随机选择到 $a_1$ 种汉堡，也不会在 $lst_{a_1}$ 处 $a_1$ 汉堡被选完。因为任意时刻属于汉堡中只可能有一个汉堡被错误的选择。

考虑优化。令 $g_i=f_i\times\frac{1}{n-i+1}$。那么转移可写作 $f_i=\sum_{j<i}g_j\times\sum_{t=j}^{n}[a_t=a_i]$。

其中 $\sum_{t=j}^{n}[a_t=a_i]$ 表示 $j$ 到 $i$ 中 $a_i$ 汉堡出现的次数。维护一个 $s_i$ 表示 $\sum_{j\le i}g_j$，枚举到 $i$ 的时候 $f_{lst_{a_i}}\gets s_{i-1}$ 即可。这样就将转移系数 $\sum_{t=j}^{n}[a_t=a_i]$ 拆到了实际意义上每一个 $a_t=a_i$ 的位置给 $f_i$ 贡献一次 $g_j$。

每次枚举到 $i$ 的时候 $f_i$ 就自动计算好了，维护 $s_i$ 即可。复杂度做到了 $O(n)$。~~代码很短。~~

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
int lst[N],n,a[N];
long double f[N],s[N];
signed main()
{
//	freopen("burger.in","r",stdin);
//	freopen("burger.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cout<<fixed<<setprecision(8);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)lst[a[i]]=i;
	f[1]=1.0,s[1]=f[1]/n;
	for(int i=2;i<=n;i++)
	{
		if(a[i]!=a[1]) f[lst[a[i]]]+=s[i-1];
		s[i]=s[i-1];
		if(lst[a[i]]==i)s[i]+=f[i]/(n-i+1);
	}
	cout<<1.0-f[n];
    return 0;
}
```
::::

[题目传送门](https://www.luogu.com.cn/problem/P3564)

## 题目大意：

给定一个长度为 $n$ 的且只由 $\texttt{p}$ 和 $\texttt{j}$ 构成的字符串，要你找出一个最长的子串，满足从左往右和从右往左扫时，任何时刻 $\texttt{p}$ 的数量都大于等于 $\texttt{j}$ 的数量。

## 思路：

首先，通过观察，不难发现满足条件的字串的两端一定都是 $\texttt{p}$，所以，我们每次都可以去除前导 $\texttt{j}$。然后，我们用 $sum1$ 和 $sum2$，分别记录 $\texttt{p}$ 和 $\texttt{j}$ 的数量（前缀），用 $s1$ 和 $s2$ 记录后缀。既然要记录前缀和后缀，那么是不是要正反都扫一遍呢？并不需要，如果当前位是 $\texttt{p}$，就 `++sum1,++s1`，否则 `++sum2,++s2`。然后在每次 $s1$ 大于等于 $s2$ 时，将 $s1$ 和 $s2$ 清零。为什么呢？

举个例子：$\texttt{pppppjjjjpjjp}$，这时，我们从前往后扫，在扫到第十位 $\texttt{p}$ 时，如果 $s1$ 和 $s2$ 没有在第五位被清零（$sum1$ 等于 $sum2$，所以不会 `break`），$s1$ 就会大于 $s2$，那么，最长串就会被记为 $\texttt{pppppjjjjp}$。但是，我们发现这个字串并不符合要求（从右往左扫），这就是因为在第五位时没有清空 $s1$ 和 $s2$，所以前面的五个 $\texttt{p}$ 对第十位的 $\texttt{p}$ 造成了影响，因为假设我们不是从**左往右扫**，而是从**右往左扫**，那么这五个 $\texttt{p}$ 对于第十位的 $\texttt{p}$ 来说是在它之后的，但却对它造成了影响，这显然是错误的。

所以，“每次 $s1$ 大于等于 $s2$ 时，将 $s1$ 和 $s2$ 清零”这个操作就是为了**清除前缀对后缀的影响**（不理解就结合前面的例子多想一会）。至于复杂度嘛，因为这个算法有点玄学，不太确定，应该是 $O(n)$。

思路提供者：[巨佬](https://www.luogu.com.cn/user/666072)（这是他的赛时思路，~~踩爆标算~~）。

## Code：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=1e6+11;
int n;
int l,r,ans;
int s1,s2;//记录后缀 
int sum1,sum2;//sum1记录p的数量，sum2记录j的数量（前缀）
char str[maxn];
signed main()
{
	freopen("1.in","r",stdin);
	std::ios::sync_with_stdio(false);
	cin>>n;
	cin>>str+1;
	l=1,r=n;
	while(str[r]=='j')--r;
	while(l<=r)
	{
		while(str[l]=='j')++l;
		int k=-1,i;
		sum1=0,sum2=0;
		for(int i=l;i<=r;++i)
		{
			if(str[i]=='p')
				++sum1,++s1;
			else
				++sum2,++s2;
			if(sum2>sum1)break;//j的数量大于p的数量，不符合要求，break 
			if(s1>=s2)//上面有解释 
				s1=0,s2=0,k=i;
		}
		if(~k)i=k; 
		ans=max(ans,i-l+1);//更新答案 
		s1=0,s2=0;
		l=i+1;
	}
	cout<<ans<<endl;
	return 0;
}

```

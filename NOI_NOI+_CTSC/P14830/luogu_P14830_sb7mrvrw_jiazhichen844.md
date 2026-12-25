这是题吗？但应该是这个题把我们抬进了决赛。

我们的 thupc 游记：https://www.luogu.com.cn/article/9kjskeov 。

题意相当于：每次给一个 $k$，求有多少 $1\le l\le r\le n$ 满足 $a_{[l,r]}=a_{[k-r,k-l]}$。

发现只能 $O(nq)$，所以不考察后缀数据结构。

考虑新构造一个串 $b$，满足 $b_i=a_{k-i}$，则只需统计 $a_{[l,r]}=rev(b_{[l,r]})$ 的对数。

但这个对于中心不恰好为 $\frac k2$ 的串会算两遍，所以加上中心恰好为 $\frac k2$ 的再除二即可。

发现这个形式非常像 manacher：如果 $a=b$ 就等价于统计回文子串的数量，所以我们考虑用类似 manacher 的手法。

注意到若区间 $[l,r]$ 是合法的且区间 $[l',r']\subseteq[l,r]$ 是合法的，则 $[l+r-r',l+r-l']$ 也是合法的。

插入特殊字符并设第 $i$ 个字符的回文半径是 $r_i$，则若 $x+r_x>i$，则 $r_i\ge \min(r_{2x-i},x+r_x-i)$。

然后注意到 manacher 的正确性与复杂度证明只依赖上面两条，所以直接上 manacher 就是对的。

复杂度 $O(qn)$。

实现时并不需要显式的把串 $b$ 建出来。

:::info[查看参考代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int a[2000005],n,q,r[2000005];
int get(int x)
{
	if(x<=0||x>n)
		return -1; 
	return a[x];
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
	{
		char c;
		cin>>c;
		a[2*i]=c-'a';
	}
	n=n*2+1;
	for(int i=1;i<=q;i++)
	{
		int k;
		cin>>k;
		k*=2;
		int mr=0,id=0;
		for(int j=1;j<=n;j++)
			r[j]=0;
		for(int j=1;j<=n;j++)
		{
			if(j<=mr)
				r[j]=min(r[2*id-j],mr-j+1);
			else
				r[j]=0;
			while(get(j+r[j])==get(k-(j-r[j]))&&get(k-(j+r[j]))==get(j-r[j])&&j+r[j]<=n&&j-r[j]>=1)
				r[j]++;
			if(j+r[j]-1>=mr)
				mr=j+r[j]-1,id=j;
		}
		int c=0;
		for(int j=1;j<=n;j++)
			c+=r[j]/2;
		cout<<(c+(r[k/2]/2))/2<<"\n";
	}
}
```
:::

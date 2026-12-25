## 前言
如果你会 exKMP 的话，这就是个相当裸的题，

就算不会也可以二分哈希，也不困难，

只要别像我跟个傻子一样死磕 KMP 就行。
## 简化题意
题目其实**大概**就是让你从 $S$ 里抠出来不相邻的两段子串，求能拼成 $T$ 的方案数。

为什么说大概呢？因为可以从 $S$ 中直接选出来 $T$。

这种情况单独直接算一下即可。

## 解法

设 $S$，$T$ 长度分别为 $n$，$m$。

### Sustack 0&1&3&4&5

把 $T$ 拆开，对所有前缀后缀做 KMP，直接统计答案。

期望复杂度：$O(nm)$。

### Substack 2

组合数学硬刚。

### Substack 6

考虑 Subatck 0&1&3&4&5 的做法，实际上可以把 $a_i=\operatorname{LCP}(T,S[i:n])$ 预处理出来来算出每个位置向前能贡献最长的前缀，后缀同理（设处理后是 $b_i$），把 $S$，$T$ 翻转即可。

#### 处理 $\{a_n\}$ 和 $\{b_n\}$

如果你会 exKMP，一眼 exKMP，可以 $O(n+m)$。

如果你比较熟二分哈希，一眼二分哈希，可以 $O(m+n+n\log m)$。

如果你死磕 KMP。。。

反正我比较菜没磕出来。。。

#### 计算答案

考虑处理出来 $\{a_n\}$ 和 $\{b_n\}$ 后怎么办。

发现 $i$，$j$ 只要满足：
$$i+m\le j$$
$$a_i+b_j\ge m$$ 

就可以产生一定贡献~~具体多少请读者自行计算。~~

然后发现是个二维偏序，

然后就完事了捏。

复杂度：$O(n+m+n\log m)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int Max=6e5+5;
//exKMP
int z[Max],p[Max];
char s[Max],t[Max];
int n,m;
void Z(char* s,int n)
{
	memset(z,0,sizeof(z));
	z[1]=n;
	int l=0,r=0;
	for(int i=2;i<=n;i++)
	{
		if(i<=r)
		{
			z[i]=min(z[i-l+1],r-i+1);
		}
		while(i+z[i]<=n&&s[i+z[i]]==s[z[i]+1])
		{
			z[i]++;
		}
		if(i+z[i]-1>r)
		{
			l=i;
			r=i+z[i]-1;
		}
	}
}
void exkmp(char* s,int n,char* t,int m)
{
	Z(t,m);
	memset(p,0,sizeof(p));
	int l=0,r=0;
	for(int i=1;i<=n;i++)
	{
		if(i<=r)
		{
			p[i]=min(z[i-l+1],r-i+1);
		}
		while(i+p[i]<=n&&s[i+p[i]]==t[p[i]+1])
		{
			p[i]++;
		}
		if(i+p[i]-1>r)
		{
			l=i;
			r=i+p[i]-1;
		}
	}
}
//
//BIT
long long tr[Max],d[Max];
#define lowbit(x) ((x)&(-x))
void add(int x,int val)
{
	x++;
	while(x<=m+1)
	{
		d[x]+=val;
		tr[x]++;
		x+=lowbit(x);
	}
}
long long query(int x)
{
	long long ans=0,sum=0,val=x;
	x++;
	while(x)
	{
		ans+=d[x];
		sum+=1ll*tr[x]*max(1ll,m-val);
		x-=lowbit(x);
	}
	return ans-sum;
}
//
int tog[2][Max];
long long ans=0;
int main()
{
	cin>>s+1>>t+1;
	n=0,m=0;
	while(s[++n]!='\0');
	while(t[++m]!='\0');
	n--;
	m--;
	exkmp(s,n,t,m);
	for(int i=1;i<=n;i++)
	{
		tog[0][i]=p[i];//处理 a_i
		//cout<<tog[0][i]<<' ';
	}//cout<<'\n';
	reverse(s+1,s+n+1);
	reverse(t+1,t+m+1);
	exkmp(s,n,t,m);
	for(int i=1;i<=n;i++)
	{
		tog[1][i]=p[n-i+1];//处理 b_i
		if(p[n-i+1]==m)
		{
			ans+=1ll*(n-i)*(n-i+1)/2;//单独处理T
			ans+=1ll*(i-m)*(i-m+1)/2;
		}
	}
	for(int i=m+1;i<=n;i++)
	{
		add(m-tog[0][i-m],min(m,tog[0][i-m]+1));
		ans+=query(tog[1][i]);//二维偏序可爱捏
	}
	cout<<ans<<'\n';
	return 0;
}
```

## 思路

### 题意转换

首先你要读懂题，给你 $a,b$ 做贡献和查询的 $c$ 要满足 $a\wedge c=a,c\wedge b=c$ ，直白一点说就是二进制下 $a$ 为 $1$ 的位置 $c$ 都为 $1$ ，$c$ 为 $1$ 的位置 $b$ 都为 $1$ 。因为 $a,b$ 给定，我们要的是与 $c$ 相关的信息。条件全部改为限制 $c$ ，相当于 $a$ 为 $1$ 的位置 $c$ 都为 $1$ ，$b$ 为 $0$ 的位置 $c$ 都为 $0$ 。

那我们每次就是在给满足二进制上一部分位为 $1$ ，一部分位为 $0$ 的所有值修改或查询。

### 暴力 $1$

我们发现 $n\le16$ 很小但还不够，直接暴力枚举 $c$ 修改和查询的复杂度是$O(2^c)$ ($c$ 是不受限制的位数)，总时间复杂度最坏是 $O(m2^n)$ 。

如果 $c$ 比较小的话就好了，可以直接暴力。

### 暴力 $2$

如果**没有**限制一部分为 $1$ 的操作，你会有什么想法？不难发现，形式与高维前缀和（[相关知识的简单介绍](https://www.cnblogs.com/storms11/p/18984733)，一定要有较为深刻的理解再看下面的东西）一模一样（为 $0$ 的位只能由 $0$ 贡献，为 $1$ 的位可以由 $0/1$ 贡献）修改都是可以简单解决，查询可以直接查。

有限制为 $1$ 怎么办？我们考虑递归加容斥。容斥就是我们先修改所有不限制这一位为 $1$ 的 $c$ 再将限制这一位为 $0$ 的 $c$ 修改回去，每次递归处理新的 $a,b$ 。有点绕，具体实现就是下面。

```cpp 
	if(a==0)
	{
		...//修改	
		return ;
	}
	int x=a&(-a);
	modify(a^x,b,k);//0/1都可以填
	modify(a^x,b^x,-k);//将填0的位置修改回去	 
```

学了上面一堆东西你发现它没有任何用，如果每次暴力修改查询复杂度不如 $O(m2^n)$ 。

### 根号神力

我们考虑每次修改都做高维前缀和非常的浪费，非常多的值没有无改变但被再算了一次。所以我们少做几次（每根号次操作做一次）。

遇到修改，我们考虑先不修改只打标记，在根号次的重构时统一修改。具体地，我们对标记数组做高维后缀和可以快速知道每个值需要修改多少，然后枚举每个值暴力修改，再做一遍高维前缀和统计答案。

遇到查询。我们知道上一次做完高维前缀和的答案，只需要考虑没被统计的修改。因为这样的修改少于根号个，所以暴力枚举修改找到查询修改 $c$ 的交集个数即可。

计算交集可以考虑 $a_1\wedge c=a_1,a_2\wedge c=a_2\Longrightarrow (a_1\vee a_2)\wedge c=(a_1\vee a_2)$ 和 $c\wedge b_1=c,c\wedge b_2=c\Longrightarrow c\wedge(b_1\wedge b_2)=c $。

还不够。我们发现这个做法要递归到 $a=0$ 的情况才能直接做，在限制 $1$ 位数比较少的情况下效率较高，在限制 $1$ 位数较多时复杂度比较劣。我们考虑与暴力一结合如果限制位数大于一半就上暴力一，否则就暴力二打标记。

## 时间复杂度分析

根号次高维前（后）缀和为 $O(2^n\sqrt{m})$ 。( $n$ 太小被我当常数吃掉了)

每次修改的复杂度为 $O(2^{n\over 2})$ ,每次查询的复杂度为 $O(\sqrt m)$ 。修改查询总时间复杂度为 $O(n\sqrt m)$ 。

预处理的复杂度为 $O(2^n)$ 次。

所以总时间复杂度为 $O(2^n\sqrt m)$。

你可以不用 $\sqrt m$ 当块长来获得更优时间复杂度。

## 代码

```cpp
#include  <bits/stdc++.h>
using namespace std;
const int N=(1<<16)+10;
#define uint unsigned int
int n,q,len;
uint cont[N],zs[N],tag[N],num[N],pres[N];
struct  node
{
	int a,b;uint k;
}cz[N];
void modify(int a,int b,uint k)
{
	if(cont[a^b]<=n/2)//不确定的个数小于n/2
	{
		int s=a^b;
		for(int t=s;;t=(t-1)&s)
		{
			//cout<<(t|a)<<'\n';
			zs[(t|a)]+=k;
			if(t==0)break;
		}
		return ;
	} 
	if(a==0)
	{
		tag[b]+=k;	
		return ;
	}
	int x=a&(-a);
	modify(a^x,b,k);//0/1都可以填
	modify(a^x,b^x,-k);//将填0的位置修改回去	 
}
void update()
{
	
	for(int i=0;i<n;i++)
		for(int j=0;j<len;j++)
			if(!((j>>i)&1))tag[j]+=tag[j^(1<<i)];
//	for(int j=0;j<len;j++)cout<<zs[j]<<" ";
//	cout<<'\n';
	for(int  i=0;i<len;i++)
	{
		zs[i]+=tag[i],pres[i]=num[i]=zs[i];
		tag[i]=0;
	}
	for(int i=0;i<n;i++)
		for(int j=0;j<len;j++)
			if((j>>i)&1)pres[j]+=pres[j^(1<<i)];
	
}
uint query(int a,int b)
{
	if(cont[a^b]<=n/2)
	{
		int s=a^b;uint res=0;
		for(int t=s;;t=(t-1)&s)
		{
			res+=num[t|a];
			if(t==0)break;
		}	
		return res;
	} 
	if(a==0)return pres[b];
	int x=a&(-a);
	return query(a^x,b)-query(a^x,b^x);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;len=(1<<n);
	for(int i=0;i<len;i++)cin>>zs[i];
	for(int i=0;i<=len;i++)cont[i]=cont[i>>1]+(i&1);
	int K=sqrt(q);
	update();
	for(int l=1,r;l<=q;l=r+1)
	{
		r=min(l+K-1,q);int cnt=0;
		for(int i=l;i<=r;i++)
		{
			int op;cin>>op;
			if(op==1)
			{
				cnt++;
				cin>>cz[cnt].a>>cz[cnt].b>>cz[cnt].k;
				if(int(cz[cnt].a&cz[cnt].b)!=cz[cnt].a)cnt--;//无意义不管
				else modify(cz[cnt].a,cz[cnt].b,cz[cnt].k); 
			}
			else
			{
				int a,b;cin>>a>>b;
				if((a&b)!=a){cout<<"0"<<'\n';continue;} 
				uint res=query(a,b);//查询此块前的 答案 
				for(int j=1;j<=cnt;j++)
				{
					int na=a|cz[j].a,nb=b&cz[j].b;
					if(int(na&nb)!=na)continue;
					res+=cz[j].k*(1<<cont[na^nb]);//巧妙的将na^nb中一的个数表示不确定的个数 
				}
				cout<<res<<'\n'; 
			} 
		} 
		update();//更新出真实值  
	}
	return 0; 
 } 
```

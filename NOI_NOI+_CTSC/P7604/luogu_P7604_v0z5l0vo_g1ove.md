# P7604
给出一个长度为 $n$ 的括号序列 $T$，求有多少种划分方案，使得 $T=uvw$，且 $uwv$ 是合法括号序列。

$n\le 10^7$。
## Solution 1

将 `(` 看做 `1`，`)` 看做 `-1`，考虑一个括号串合法的充要条件：

+ 总和为 $0$
+ 所有前缀和均不小于 $0$

问题转化为：给你一个 $-1,1$ 序列，问你将 $uvw$ 变成 $uwv$ 有多少种和法情况。

形式化的，令前缀和数组为 $s$，求满足条件的二元组 $(l,r) $ 个数：

+ $0\le l<r<n$ ①
+ $\min s_{r+1\sim n}-s_r+s_l\ge 0$ ②
+ $\min s_{l+1\sim r}+s_n-s_r\ge 0$ ③
+ $\min s_{1\sim l}\ge 0$ ④

容易找到最大的 $\text{last}$ 满足 $\min s_{1\sim \text{last}}\ge 0$ 可以处理限制④。

考虑从左往右扫 $r$，我们题目保证 $s_n=0$，将③整理一下，不难发现整理完合法的 $l$ 是一段区间，记 $p$ 为最后一个合法的 $l$。

现在转化为：

+ $\min s_{r+1\sim n}-s_r+s_l\ge 0$
+ $l\ge p$
+ $l \le \text{last}$
+ $0\le l<r<n$

$l\in[p,\text{last}]$ 不好处理，考虑差分，转化为问题 $[0,p-1]$ 和 $[0,\text{last}]$ 最后作差即可。 

记 $c_r=s_r - \min s_{r+1\sim n}$。

那么问题转化为在 $\forall x\in[1,pos],s_x\ge c_r$ 的 $x$ 个数。

### Part 1:$O(n\log n)$
怎么找 $p$ 呢？可以把 $s$ 的所有数从大往小扫用并查集找到即可。

最后统计二维数点使用 BIT 即可。

时间复杂度 $O(n\log n)$。
### Part 2:$O(n)$
此做法依赖 $s_i-s_{i-1}\in\{1,-1\}$ 的性质。

不难发现函数 $s$ 是连续的，因此有非常优美的性质。画出来就是一条连续的线段，且 $\forall s_i\in[-\frac{n}{2},\frac{n}{2}]$。

怎么找 $p$ 呢？只需要找到 $r$ 之前最后一个出现的 $s_r-1$ 即可，然后考虑下一位是升还是降，就可以快速找到位置或者判断没有位置。

那么怎么求二维数点呢？我们开一个答案桶。假设有两个位置 $p_1,p_2$ 满足 $s_{p_1}=s_{p_2}$，那么我们只需要判断这一段是上升的还是下降的就可以判断这一段要不要统计进答案。最后再处理最后一个数到当前数的答案就行。

注意不要用 `vector` 存差分，效率很低，用链表即可。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned ll
#define pb emplace_back
#define ls(u) tr[u].l
#define rs(u) tr[u].r
#define fi first
#define se second
#define mp make_pair
#define N 10000005
using namespace std;
char t[N];
int n,s[N],suf[N],last;
ll res;
int tmp[N*2],*lst=&tmp[N],t2[N*2],*sum=&t2[N];
int head[N],tot=1;
struct edge{
	int next,w,c;
}e[N*2];
void add(int u,int w,int c)
{
	e[tot]=(edge){head[u],w,c};
	head[u]=tot++;
}
int main()
{
	scanf("%s",t+1);
	n=strlen(t+1);
	for(int i=1;i<=n;i++) s[i]=s[i-1]+(t[i]=='('?1:-1);
	suf[n+1]=N;last=n-1;
	for(int i=n;i>=1;i--) suf[i]=min(suf[i+1],s[i]);
	for(int i=1;i<=n;i++) if(s[i]<0) {last=i-1;break;}
	memset(tmp,-1,sizeof tmp);
	lst[0]=0;
	for(int i=1;i<n;i++)//R 
	{
		int p=lst[s[i]-1];
		if(p==-1)
		{
			if(s[i]<=0) p=0;
		}
		else
		{
			if(s[p+1]==s[p]+1){++p;}
			else p=-1; 
		}
		lst[s[i]]=i;
		if(p>last||p==-1) continue;
		if(p) add(p-1,s[i]-suf[i+1],-1);
		add(min(last,i-1),s[i]-suf[i+1],1);
	}
	memset(tmp,-1,sizeof tmp);
	memset(t2,0,sizeof t2);
	for(int i=0;i<n;i++)
	{
		sum[s[i]]++;
		if(s[lst[s[i]]+1]==s[i]+1) sum[s[i]]+=i-lst[s[i]]-1;
		lst[s[i]]=i;
		for(int x=head[i];x;x=e[x].next)
		{
			int all=sum[e[x].w];
			if(s[i]>=e[x].w) all+=i-lst[e[x].w];
			res+=all*e[x].c;
		}
	}
	printf("%lld",res);
	return 0;
}
```

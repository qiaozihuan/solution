### 题意简述

给定长为 $n(1\le n\le 5\times10^5)$ 的序列 $a_i$，$q(1\le q\le 5\times10^5)$ 次询问，每次给出 $l,r$，问满足 $l\le i<j<k\le r,a_i=a_k>a_j$ 的 $(i,j,k)$ 组数。

### 题目分析

裸的莫队。~~一开始看到 5e5 的范围还以为是 polylog，后来才发现时限 3s……~~

考虑转化一下求的答案。首先，当 $i$ 和 $k$ 固定时，答案就为 $i+1\sim k-1$ 中满足 $a_j<a_i=a_k$ 的 $j$ 数量。差分一下就是 $1\sim k-1$ 中满足 $a_j<a_i$ 的 $j$ 数量减去 $1\sim i$ 中满足 $a_j<a_i$ 的 $j$ 数量。

不妨设 $1\sim i-1$ 中满足 $a_j<a_i$ 的 $j$ 个数为 $b_i$（可用树状数组求），则原问题的答案就是 $\displaystyle\sum_{i=l}^r\sum_{j=l}^{i-1}([a_i=a_j]\times (b_i-b_j))$。考虑莫队过程中左右端点增/减时分别会发生什么（设原端点为 $l,r$）：

- 右端点增

	答案增加 $\displaystyle\sum_{i=l}^{r}([a_{r+1}=a_i]\times (b_{r+1}-b_i))=b_{r+1}\left(\sum_{i=l}^{r}[a_{r+1}=a_i]\right)-\sum_{i=l}^{r}([a_{r+1}=a_i]\times b_i)$。

- 右端点减

	答案减少 $\displaystyle\sum_{i=l}^{r-1}([a_{r}=a_i]\times (b_{r}-b_i))=b_r\left(\sum_{i=l}^{r-1}[a_{r}=a_i]\right)-\sum_{i=l}^{r-1}([a_{r}=a_i]\times b_i)$。
    
- 左端点减

	答案增加 $\displaystyle\sum_{i=l}^{r}([a_{l-1}=a_i]\times (b_i-b_{l-1}))=\sum_{i=l}^{r}([a_{l-1}=a_i]\times b_i)-b_{l-1}\left(\sum_{i=l}^{r}[a_{l-1}=a_i]\right)$。
    
- 左端点增

	答案减少 $\displaystyle\sum_{i=l+1}^{r}([a_{l}=a_i]\times (b_i-b_{l}))=\sum_{i=l+1}^{r}([a_{l}=a_i]\times b_i)-b_l\left(\sum_{i=l+1}^{r}[a_{l}=a_i]\right)$。
    
那么我们就只需要对于值 $a_i$，维护对应 $i$ 的个数及 $b_i$ 之和即可。综上，求 $b_i$ 部分时间复杂度 $O(n\log n)$，莫队部分 $O(n\sqrt m)$，可以通过本题。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,T,a[500010],b[500010],c[500010],cnt[500010];
long long sum[500010],now,ans[500010];
struct query
{
	int l,r,id;
	friend bool operator <(query a,query b) 
	{
		if(a.l/T^b.l/T)
			return a.l/T<b.l/T;
		return a.l/T&1?a.r/T<b.r/T:a.r/T>b.r/T; 
	}
}Q[500010];
template<typename T>void rd(T &x)
{
	T f=1;
	x=0;
	char c=getchar();
	for(;c>'9'||c<'0';c=getchar())
		if(c=='-')
			f=-1;
	for(;c<='9'&&c>='0';c=getchar())
		x=(x<<3)+(x<<1)+c-'0';
	x*=f;
}
template<typename T>void wt(T x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>=10)
		wt(x/10);
	putchar(x%10+'0');
}
void add(int x,int y)
{
	for(;x<=n;x+=x&-x)
		c[x]+=y;
}
int ask(int x)
{
	int res=0;
	for(;x;x-=x&-x)
		res+=c[x];
	return res;
}
void addL(int x)
{
	now+=sum[a[x]]-1ll*b[x]*cnt[a[x]];
	cnt[a[x]]++;
	sum[a[x]]+=b[x];
}
void delL(int x)
{
	sum[a[x]]-=b[x];
	cnt[a[x]]--;
	now-=sum[a[x]]-1ll*b[x]*cnt[a[x]];
}
void addR(int x)
{
	now+=1ll*cnt[a[x]]*b[x]-sum[a[x]];
	cnt[a[x]]++;
	sum[a[x]]+=b[x];
}
void delR(int x)
{
	sum[a[x]]-=b[x];
	cnt[a[x]]--;
	now-=1ll*cnt[a[x]]*b[x]-sum[a[x]];
}
int main()
{
	rd(n),rd(q);
	for(int i=1;i<=n;i++)
	{
		rd(a[i]);
		b[i]=ask(a[i]-1);
		add(a[i],1);
	}
	T=sqrt(n);
	for(int i=1;i<=q;i++)
	{
		rd(Q[i].l),rd(Q[i].r);
		Q[i].id=i;
	}
	sort(Q+1,Q+q+1);
	for(int i=1,L=1,R=0;i<=q;i++)
	{
		while(L>Q[i].l)
			addL(--L);
		while(R<Q[i].r)
			addR(++R);
		while(L<Q[i].l)
			delL(L++);
		while(R>Q[i].r)
			delR(R--);
		ans[Q[i].id]=now;
	}
	for(int i=1;i<=q;i++)
		wt(ans[i]),putchar('\n');
	return 0;
}
```

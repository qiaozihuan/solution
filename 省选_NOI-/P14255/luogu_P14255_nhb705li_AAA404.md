水题，比 T2 好想，但是代码难度比较高。

不难发现 $i$ 号站不能到达的是紧接在其后的一段连续区间，记右端点为 $b_i$。

同时因为每次修改是对一个区间内所有列车删掉，所以 $b_i$ 单调不降。

大概画个图就知道，要求的是 $\min_{i\le x}\{p_{\max(b_i+1,y)}-p_i\}$。

考虑分类讨论：

- $b_i+1\le y$，贡献为 $p_y-p_i$，因为要求最小值所以取到最大的 $i$；
- $b_i+1>y$，贡献为 $p_{b_i+1}-p_i$，这个东西只与 $i$ 有关，考虑找个 ds 瞎几把维护一下。

然后找两个情况分界点因为单调性可以二分。

接着先想修改，发现修改的形式是序列 $b$ 区间对 $y$ 取 $\max$。

那么这一时刻就有小朋友要说了：啊主播主播这个我会，吉司机线段树！

好的然后你准备怎么查询呢。

可能可以做但是我赛时在梦游，不管了我们有别的做法。

你看啊 $b$ 有单调性诶，那能对 $y$ 取 $\max$ 被修改的是不是一段连续的区间，那这个是不是可以二分。

那么现在变成了区间覆盖，但是你发现你还是不会查询。

考虑线段树直接维护所有信息，首先维护区间最大 $b_i$，用于线段树二分找出分界点。

然后直接维护答案，区间 $b$ 覆盖直接打标记，对每个线段树节点，我们维护的是答案最小值，修改时当前区间 $b_i$ 均相同，所以考虑直接取得最大 $p_i$ 计算答案。

询问的时候直接区间查询就行。

复杂度：$O(Tm\log n)$。

```cpp
#include<bits/stdc++.h>
#define itn int
#define tin int
#define nit int
#define tni int
#define nti int
#define scnaf scanf
#define ptrinf printf
#define icn cin
#define cni cin
#define inc cin
#define nci cin
#define nic cin
#define cuot cout
#define ocut cout
#define fro for
// #define int long long
using namespace std;
const int N=1e5+5;
int n,T,b[N],p[N],m;
long long tag[N<<2],val[N<<2],mx_b[N<<2];
void build(int rt,int l,int r)
{
	tag[rt]=-1;
	if(l==r){val[rt]=p[b[l]+1]-p[l];mx_b[rt]=b[l];return;}
	int mid=l+r>>1;
	build(rt<<1,l,mid);build(rt<<1|1,mid+1,r);
	val[rt]=min(val[rt<<1],val[rt<<1|1]);
	mx_b[rt]=max(mx_b[rt<<1],mx_b[rt<<1|1]);
}
void pushdown(int rt,int l,int r)
{
	if(tag[rt]!=-1)
	{
		tag[rt<<1]=tag[rt],tag[rt<<1|1]=tag[rt];
		int mid=l+r>>1;
		val[rt<<1]=p[tag[rt]+1]-p[mid];
		val[rt<<1|1]=p[tag[rt]+1]-p[r];
		mx_b[rt<<1]=tag[rt],mx_b[rt<<1|1]=tag[rt];
		tag[rt]=-1;
	}
}
int query1(int rt,int l,int r,int k)
{
	if(l==r)return l;
	pushdown(rt,l,r);
	int mid=l+r>>1;
	if(mx_b[rt<<1]>=k)return query1(rt<<1,l,mid,k);
	else return query1(rt<<1|1,mid+1,r,k);
}
void modify(int rt,int l,int r,int a,int b,int k)
{
	if(a>b)return;
	if(a<=l&&r<=b)
	{
		tag[rt]=k;
		val[rt]=p[k+1]-p[r];
		mx_b[rt]=k;
		return;
	}
	pushdown(rt,l,r);
	int mid=l+r>>1;
	if(a<=mid)modify(rt<<1,l,mid,a,b,k);
	if(b>mid)modify(rt<<1|1,mid+1,r,a,b,k);
	val[rt]=min(val[rt<<1],val[rt<<1|1]);
	mx_b[rt]=max(mx_b[rt<<1],mx_b[rt<<1|1]);
}
long long query2(int rt,int l,int r,int a,int b)
{
	if(a>b)return 2e9;
	if(a<=l&&r<=b)return val[rt];
	pushdown(rt,l,r);
	int mid=l+r>>1;long long ans=2e9;
	if(a<=mid)ans=min(query2(rt<<1,l,mid,a,b),ans);
	if(b>mid)ans=min(query2(rt<<1|1,mid+1,r,a,b),ans);
	return ans;
}
inline int read()
{
	char ch=getchar();int s=0,w=1;
	while(ch<'0' || ch>'9'){if(ch=='-')w=-1;ch=getchar();}
	while(ch>='0' && ch<='9'){s=s*10+ch-48;ch=getchar();}
	return s*w;
}
int main()
{
	clock_t c1=clock();
#ifdef LOCAL
 	freopen("1.in","r",stdin);
 	freopen("1.out","w",stdout);
#endif
    // ios::sync_with_stdio(0);
 	// cin.tie(0);cout.tie(0);
	T=read();
	while(T--)
	{
		n=read(),m=read();
		for(int i=1;i<=n;i++)p[i]=read(),b[i]=i-1;
		p[n+1]=2e9;
		build(1,1,n);
		while(m--)
		{
			int op=read(),x=read(),y=read();
			if(op==1)
			{
				int pos=query1(1,1,n,y)-1;
				modify(1,1,n,x,pos,y);
			}
			else
			{
				int pos=min(query1(1,1,n,y)-1,x);
				long long ans=(pos)?(p[y]-p[pos]):1e18;
				ans=min(ans,query2(1,1,n,pos+1,x));
				if(ans>=1e9)puts("-1");
				else printf("%lld\n",ans);
			}
		}
	}
#ifdef LOCAL
	cerr<<"Time used:"<<clock()-c1<<"ms";
#endif
 	return 0;
}
```

声明：这篇题解所用的方法不是出题人所希望能通过的，具体见[这里](https://www.luogu.com.cn/discuss/1050621)。

题目主要是问在区间内有多少个连续子区间中的逆序对数量在给定范围之间

我们可以想到，如果固定下来子区间的左端点，那么逆序对数量符合要求的右端点一定是一个区间，记为 $p_i$ 到 $q_i$。

在求出来了每个左端点对应的范围之后，可以建立一个有 $n$ 个历史版本的主席树维护合法区间数量，第 $i$ 个历史版本是在第 $i+1$ 个历史版本的基础上在 $p_i$ 到 $q_i$ 的区间都 $+1$。

然后在进行查询的时候对第 $l$ 个和第 $r+1$ 个历史版本进行差分，求出来在这些历史版本中间在 $l$ 到 $r$ 的总和就是答案了。

再回到一开始的地方，怎么求出 $p_i$ 和 $q_i$ 呢？注意到对于所有 $i<j$，显然有 $p_i<p_j$ 和 $q_i<q_j$ 成立。

可以用尺取法求出来 $p_i$ 和 $q_i$。首先用树状数组维护现在考虑的区间内每一个值出现了多少次。然后在后面加入一个数的时候产生的逆序对数量等于之前已经加入的比这个数字大的数字数量。在前面删掉一个数字同理。

可以先从 $1$ 开始暴力在区间后面加入数字，求出来 $p_1$ 的值。然后每次先删除最前面的数，然后不断在后面加入新的数直到逆序对数量第一次达到 $c$。

$q$ 同理，但是可能会有更多的细节。

然后应该到这里就分析完题目了，这个做法的时间复杂度和空间复杂度应该都是 $O(n\log n)$，理论上应该可以通过，但是可能在实现的时候需要进行一些优化，不然的话就会像我一样既超时又爆空间。

所以这是通过我卡常得到的一些启示：

- 主席树占用的时间和空间都是最多的，所以在优化的时候应该主要优化主席树。

- 因为主席树的节点可能有 $3 \times 10^7$ 个，所以说需要删除所有可以不储存的内容。

- 主席树的节点如果用结构体的话可能会占用更多空间，因为对齐结构体会造成大量空间浪费，但是实际上子任务四只减少了 4MB 空间，相比于上一个优化一次性减少 10MB 相去甚远。但是如果使用结构体的话因为访问更加连续，所以可以使子任务四时间减少 $20$ 毫秒。

- 可以减少不必要的节点创建，在修改的时候不需要每次都需要下传懒标记。

- 到这里子任务五已经不超空间了，但是大概超了 400ms 时间。对了，还有一个优化被忘记了。输入输出还可以优化。关闭流同步的优化程度是不够的，需要使用 `fread` 和 `getchar` 等字节读入输出方法才勉强可以不超时。现在时间已经降低到了 1.50s 左右，因为评测机波动，时间可能会有十到二十毫秒的波动，导致可能会超时。不过应该可以凭借运气堆概率刷出来全部不超时了。

- 但是其实如果用 C++98 的话时间就会减少到 1.2s 左右，终于能通过这道题了。

最后是写了很久的代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace FastIO {char buf[1 << 21], *p1 = buf, *p2 = buf;
#define getchar() (p1 == p2 && (p1 = buf, p2 = (p1 + fread(buf, 1, 1 << 21, stdin))) == p1 ? EOF : *p1++)
template <typename T> inline T read() {T x = 0, w = 0; char ch = getchar(); while (ch < '0' || ch > '9') w |= (ch == '-'), ch = getchar(); while ('0' <= ch && ch <= '9') x = x * 10 + (ch ^ '0'), ch = getchar(); return w ? -x : x; }template <typename T> inline void write(T x) { if (!x) return; write<T>(x / 10), putchar((x % 10) ^ '0'); }
template <typename T> inline void print(T x) { if (x > 0) write<T>(x); else if (x < 0) putchar('-'), write<T>(-x); else putchar('0'); }
template <typename T> inline void print(T x, char en) { print<T>(x), putchar(en); }
}; using namespace FastIO;
#undef getchar()
//需要完成的数据结构：
//树状数组
//主席树(区间加,区间查询)
int bit[1000005];
int lowbit(int x)
{
	return x&-x;
}
void change(int id,int delta)
{
	for(int i=id;i<=1e6;i+=lowbit(i))
		bit[i]+=delta;
	return ;
}
int query(int id)
{
	int sum=0;
	for(int i=id;i;i-=lowbit(i))
		sum+=bit[i];
	return sum;
}
int query(int l,int r)
{
	if(r<l)
		return 0;
	return query(r)-query(l-1);
}
int n,a[500005],q,l[500005],r[500005];
long long c,d;
int root[500005];
const int w=3.5e7;
int ls[w],rs[w],lazy[w];
long long sum[w];
int cnt;
void create(int id,int l,int r)
{
	if(ls[id]==0&&rs[id]==0&&l!=r)
	{
		ls[id]=++cnt;
		rs[id]=++cnt;
	}
	return ;
}
void copy(int u,int v)
{
    ls[v]=ls[u];
    rs[v]=rs[u];
    lazy[v]=lazy[u];
    sum[v]=sum[u];
}
void update(int id,int l,int r)
{
	create(id,l,r);
	if(lazy[id])
	{
		if(l!=r)
		{
			copy(ls[id],++cnt);
			lazy[cnt]+=lazy[id];
			ls[id]=cnt;
			copy(rs[id],++cnt);
			lazy[cnt]+=lazy[id];
			rs[id]=cnt;
		}
		sum[id]+=1ll*(r-l+1)*lazy[id];
		lazy[id]=0;
	}
	return ;
}
int change(int id,int ll,int rr,int l,int r,int delta)
{
	if(ll==l&&rr==r)
	{
	    copy(id,++cnt);
		lazy[cnt]+=delta;
		return cnt;
	}
	create(id,ll,rr);
	copy(id,++cnt);
	int q=cnt;
	sum[q]+=1ll*(r-l+1)*delta;
	int mid=ll+rr>>1;
	bool f1=(l<=mid),f2=(mid<r);
	if(f1&&f2)
	{
		ls[q]=change(ls[id],ll,(ll+rr)/2,l,mid,delta);
		rs[q]=change(rs[id],(ll+rr)/2+1,rr,mid+1,r,delta);
	}
	else if(f1&&!f2)
		ls[q]=change(ls[id],ll,(ll+rr)/2,l,r,delta);
	else if(!f1&&f2)
		rs[q]=change(rs[id],(ll+rr)/2+1,rr,l,r,delta);
	return q;
}
long long query(int id,int ll,int rr,int l,int r)
{
	update(id,ll,rr);
	if(ll==l&&rr==r)
		return sum[id];
	int mid=ll+rr>>1;
	bool f1=(l<=mid),f2=(mid<r);
	if(f1&&f2)
		return query(ls[id],ll,(ll+rr)/2,l,mid)+query(rs[id],(ll+rr)/2+1,rr,mid+1,r);
	else if(f1&&!f2)
		return query(ls[id],ll,(ll+rr)/2,l,r);
	else
		return query(rs[id],(ll+rr)/2+1,rr,l,r);
}
int main()
{
    n=read<int>();
    c=read<long long>();
    d=read<long long>();
	for(int i=1;i<=n;i++)
		a[i]=read<int>();
	long long sum=0;
	int cur=0;
	for(int i=1;i<=n;i++)
	{
		sum+=query(a[i]+1,5e5);
		change(a[i],1);
		if(sum>=c)
		{
			cur=i;
			break;
		}
	}
	l[1]=cur;
	for(int i=2;i<=n;i++)
	{
		sum-=query(1,a[i-1]-1);
		change(a[i-1],-1);
		while(cur<n&&sum<c)
		{
			sum+=query(a[++cur]+1,5e5);
			change(a[cur],1);
		}
		if(sum<c)
		{
			for(int j=i;j<=n;j++)
				l[j]=-1;
			break;
		}
		l[i]=cur;
	}
	sum=0;
	for(int i=1;i<=1e6;i++)
		bit[i]=0;
	cur=-1;
	for(int i=1;i<=n;i++)
	{
		sum+=query(a[i]+1,5e5);
		change(a[i],1);
		if(c<=sum&&sum<=d)
			cur=i;
		if(sum>d)
		{
			cur=i-1;
			sum-=query(a[i]+1,5e5);
			change(a[i],-1);
			break;
		}
	}
	r[1]=cur;
	for(int i=2;i<=n;i++)
	{
		if(cur==-1)
		{
			for(int j=1;j<=n;j++)
				r[i]=-1;
			break;
		}
		sum-=query(1,a[i-1]-1);
		change(a[i-1],-1);
		while(cur<n&&sum<=d)
		{
			cur++;
			sum+=query(a[cur]+1,5e5);
			change(a[cur],1);
		}
		if(sum<c)
		{
			for(int j=i;j<=n;j++)
				r[j]=-1;
			break;
		}
		if(sum>d)
			r[i]=cur-1;
		else
			r[i]=cur;
	}
	for(int i=n;i>=1;i--)
	{
		if(r[i]<l[i]||l[i]==-1||r[i]==-1)
			root[i]=root[i+1];
		else
			root[i]=change(root[i+1],1,n,l[i],r[i],1);
	}
	q=read<int>();
	for(int i=1;i<=q;i++)
	{
		int l,r;
		l=read<int>();
		r=read<int>();
		print(query(root[l],1,n,l,r)-query(root[r+1],1,n,l,r),'\n');
	}
	return 0;
}
```

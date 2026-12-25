### 思路

考虑最大化子序列的字典序。

在区间 $[l,r]$ 中，我们肯定要尽可能在前面多选 $1$。但是当选了一个 $1$ 之后，即使选上后面所有的数都选了，也达不到 $k$ 个，就不合法了。因此考虑二分，找到一个最优决策点，选上这个点前面的所有 $1$，如果数量不够，那么就把这个点之后的选上作为填补。也就是求满足 $cnt_{mid}+r-mid\ge k$ 的最大的 $mid$，其中 $cnt_{mid}$ 表示 $[l,mid]$ 之间 $1$ 的个数。

然后前面区间异或，由于我认为离散化比较困难，所以直接动态开点线段树维护，维护每个区间 $1$ 的个数和二进制数值，后者按照线段树维护哈希的方法进行合并。

时间复杂度 $O(m\log n+q\log^2 n)$，有点紧张，但尚可接受。对于空间复杂度，我们需要区间查询 $q\log^2 n $ 次，每次都要新建节点，导致空间复杂度很高。因此考虑优化。

### 空间复杂度优化

+ 别 `#define int long long`。

+ 观察到是修改之后再查询，因此我们可以对线段树上的叶子节点进行特判，直接返回叶子管辖的区间和查询区间的交集，空间复杂度的问题就解决了，同时还优化了一定的常数。

但是线段树常数过大，过不了，还需优化一下常数。

### 常数优化

+ 快读快写。

+ 计算哈希值的时候，我们需要求 $2^n$。由于底数固定，可以考虑光速幂把求 $2^n$ 从 $O(\log n)$ 优化到 $O(\sqrt{mod})$ 预处理，$O(1)$ 查询。具体地，预处理 $2^0,2^1\dots 2^{\sqrt{mod}}$ 和 $2^{2\sqrt{mod}}$，$2^{3\sqrt{mod}}\dots 2^{mod}$。然后就能快速解决问题了。

常数很大，可能过不了，我用 C++98 交了十几发才过。

```cpp
#include<bits/stdc++.h>
#define Pow(x) ((long long)p2[(x)/block]*p1[(x)%block]%mod)
#define mod 1000000007
#define N 200005
using namespace std;
struct Node{int len,Hash;};
struct Data
{
	int ls,rs,sum,len,Hash;
	bool tag;
}t[N*24];
int n,m,q,len,minn,maxx,cnt=1,block,p1[N],p2[N];
int read()
{
	int x=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') x=x*10+c-48,c=getchar();
	return x;
}
void write(int x)
{
	if(x>9) write(x/10);
	putchar(x%10+48);
	return;
}
void maketag(int k)
{
	t[k].tag^=1;
	t[k].sum=t[k].len-t[k].sum;
	t[k].Hash=Pow(t[k].len)-1-t[k].Hash;
	return;
}
void pushdown(int k)
{
	if(!t[k].tag) return;
	maketag(t[k].ls);
	maketag(t[k].rs);
	t[k].tag=0;
	return;
}
void update(int k,int l,int r,int ql,int qr)
{
	if(ql<=l&&r<=qr)
	{
		maketag(k);
		return;
	}
	int mid=l+r>>1;
	if(!t[k].ls)
	{
		t[k].ls=++cnt;
		t[t[k].ls].len=mid-l+1;
	}
	if(!t[k].rs)
	{
		t[k].rs=++cnt;
		t[t[k].rs].len=r-mid;
	}
	pushdown(k);
	if(ql<=mid) update(t[k].ls,l,mid,ql,qr);
	if(qr>mid) update(t[k].rs,mid+1,r,ql,qr);
	t[k].sum=t[t[k].ls].sum+t[t[k].rs].sum;
	t[k].Hash=((long long)t[t[k].ls].Hash*Pow(t[t[k].rs].len)+t[t[k].rs].Hash)%mod;
	return;
}
int query1(int k,int l,int r,int ql,int qr)
{ 
	if(ql<=l&&r<=qr) return t[k].sum;
	if(!t[k].ls&&!t[k].rs)
	{
		if(!t[k].sum) return 0;
		minn=max(l,ql);
		maxx=min(r,qr);
		return maxx-minn+1;
	}
	int mid=l+r>>1,res=0;
	pushdown(k);
	if(ql<=mid) res+=query1(t[k].ls,l,mid,ql,qr);
	if(qr>mid) res+=query1(t[k].rs,mid+1,r,ql,qr);
	return res;
}
Node query2(int k,int l,int r,int ql,int qr)
{
	if(ql<=l&&r<=qr) return Node{t[k].len,t[k].Hash};
	if(!t[k].ls&&!t[k].rs)
	{
		Node res;
		minn=max(l,ql);
		maxx=min(r,qr);
		res.len=maxx-minn+1;
		if(!t[k].sum) res.Hash=0;
		else res.Hash=Pow(maxx-minn+1)-1;
		return res;
	}
	int mid=l+r>>1,check=0;
	Node res;
	pushdown(k);
	if(ql<=mid)
	{
		res=query2(t[k].ls,l,mid,ql,qr);
		check=1;
	}
	if(qr>mid)
	{
		Node now=query2(t[k].rs,mid+1,r,ql,qr);
		if(!check) res=now;
		else
		{
			res.Hash=((long long)res.Hash*Pow(now.len)+now.Hash)%mod;
			res.len+=now.len;
		}
	}
	return res;
}
signed main()
{
	n=read(),m=read(),q=read();
	block=sqrt(mod);
	p1[0]=p2[0]=1;
	for(int i=1;i<=block;i++) p1[i]=p1[i-1]*2%mod;
	for(int i=1;i<=block;i++) p2[i]=(long long)p2[i-1]*p1[block]%mod;
	t[1].len=n;
	for(int i=1;i<=m;i++)
	{
		int x,y;
		x=read(),y=read();
		update(1,1,n,x,y);
	}
	for(int i=1;i<=q;i++)
	{
		int x,y,z,res=0;
		x=read(),y=read(),z=read();
		int l=x-1,r=y,mid,sum,tmp;
		while(l<r)
		{
			mid=l+r+1>>1;
			tmp=query1(1,1,n,x,mid);
			if(tmp+(y-mid)>=z) l=mid;
			else r=mid-1;
		}
		if(x>l) sum=0;
		else sum=tmp;
		if(z<=sum) write(Pow(z)-1);
		else
		{
			z-=sum;
			res=Pow(sum)-1;
			Node w=query2(1,1,n,l+1,min(y,l+z));
			res=((long long)res*Pow(w.len)+w.Hash)%mod;
			write((res+mod)%mod);
		}
		putchar('\n');
	}
	return 0;
}
```

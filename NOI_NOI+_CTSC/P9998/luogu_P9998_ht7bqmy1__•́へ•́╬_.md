qwq。

## 思路

考虑序列分块。

把数字 $x$ 抽象成 `A`，gap 抽象成 `B`。计数形如 `ABA` 的东西，只需要分块维护 `A`、`B`、`AB`、`BA`、`ABA` 的数量，再合起来即可。

推平一块是 $\mathcal O(1)$ 的，散块操作最多 $\mathcal O(n+m)$ 次。只要重构做到 $\mathcal O(B)$，取 $B=\sqrt n$，复杂度就是 $\mathcal O(n\sqrt n)$ 的。

重构的时候要对于块内出现的 $B$ 个数字，都分别求出那四样（`B` 除外）。另外三样直接在 `A` 处贡献即可，难点在于 `ABA`，不能在 `B` 处进行贡献。

dx 告诉我们，要计数 `ABA`，可以拿 `??A` 减去 `BAA`。`BAA` 可踏马比 `ABA` 简单多了，在中间的那个 `A` 处贡献即可。

## code

大青蛙把空间限制缩小了，需要逐块处理做到线性空间。

注意两块之间可能会有一个 gap，要注意存一下上一个块的最后一个数字，跑到下一个块的时候捡起来处理这个 gap。这一点是不逐块处理的时候不用考虑的。

即使使用了逐块处理，仍然建议使用一个数字到四元组的映射，只开 $B$ 个四元组。

同学强神 DitaMirika 突然提醒我，`AB` 可以拿 `??` 减 `BA`。快了一点。还有就是 `BAA` 可以在 `BA` 的基础上一并统计。快了一点。

最后大概是 40s 2.8k。

```cpp
#include<stdio.h>
#include<string.h>
#define N 500009
#define B 10
inline char nc()
{
	static char buf[99999],*l,*r;
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
inline void pc(char x)
{
	static char buf[99999],*r=buf;
	(!x||(*r++=x,r==buf+99999))&&(fwrite(buf,1,r-buf,stdout),r=buf);
}
int n,m,a[N],o[N],l[N],r[N],x[N],gap,lst[N];bool sta;short id[N];
struct node
{
	long long cnt,lft,rgt,lr;
	inline void clear(){cnt=lft=rgt=lr=0;}
}b[1<<B],ans[N];
inline void clear(int i)
{
	if(sta)b[id[a[i<<B]]].clear(),id[a[i<<B]]=-1,sta=0;
	else for(int j=i<<B;j<n&&j<i+1<<B;++j)if(~id[a[j]])
		b[id[a[j]]].clear(),id[a[j]]=-1;
	gap=0;
}
inline void pd(int i)
{
	if(sta)for(int j=i<<B|1;j<n&&j<i+1<<B;++j)a[j]=a[j-1];
	clear(i);
}
inline void build(int i)
{
	for(int j=i<<B;j<n&&j<i+1<<B;++j)
	{
		if(id[a[j]]>>31)id[a[j]]=j&(1<<B)-1;
		b[id[a[j]]].lr+=gap*b[id[a[j]]].cnt++;
		b[id[a[j]]].lr-=b[id[a[j]]].rgt;
		b[id[a[j]]].rgt+=gap;
		if(j<n-1)if(j<(i+1<<B)-1)if(a[j]^a[j+1])++gap;
	}
	for(int j=0;j<1<<B;++j)if(id[a[i<<B|j]]==j)
		b[j].lft=b[j].cnt*gap-b[j].rgt;
}
main()
{
	read(n);read(m);for(int i=0;i<n;read(a[i++]));
	for(int i=0;i<m;++i)read(o[i]),read(l[i]),--l[i],
		read(r[i]),--r[i],read(x[i]);
	for(int i=0;i<=n-1>>B;++i)
	{
		memset(b,0,sizeof(b));memset(id,-1,sizeof(id));
		gap=sta=0;build(i);
		for(int j=0,o,l,r,x;j<m;++j)if(o=::o[j],l=::l[j],r=::r[j],
			x=::x[j],l>>B<=i&&r>>B>=i)if(o^2)
			if(l>>B==i||r>>B==i)
			{
				pd(i);
				for(int j=l>i<<B?l:i<<B;j<=r&&j<i+1<<B;a[j++]=x);
				build(i);
			}
			else clear(i),a[i<<B]=x,sta=1,id[x]=0,
				b[0]=(node){1<<B,0,0,0};
		else
		{
			node&y=ans[j];
			if(l>>B^i)if(lst[j]^a[i<<B])y.lft+=y.cnt;
			if(sta)
			{
				if(a[i<<B]==x)
					if(l>>B==i)if(r>>B==i);
					else y.cnt+=(i+1<<B)-l;//第一个散块
					else if(r>>B==i)y.lr+=((r^i<<B)+1)*y.lft;//最后一个散块
					else y.cnt+=1<<B,y.lr+=y.lft<<B;
				lst[j]=a[i<<B];
				continue;
			}
			lst[j]=a[(i+1<<B)-1];
			if(l>>B==r>>B)
			{
				for(;l<=r;++l)
				{
					if(a[l]==x)++y.cnt,y.lr+=y.lft;
					if(l^r)if(a[l]^a[l+1])y.lft+=y.cnt;
				}
				continue;
			}
			if(l>>B==i)//第一个散块
				for(int j=l;j>>B==i;++j)
				{
					if(a[j]==x)++y.cnt,y.lr+=y.lft;
					if(j+1^i+1<<B)if(a[j]^a[j+1])y.lft+=y.cnt;
				}
			else if(r>>B==i)//最后一个散块
				for(int j=i<<B;j<=r;++j)
				{
					if(a[j]==x)++y.cnt,y.lr+=y.lft;
					if(j^r)if(a[j]^a[j+1])y.lft+=y.cnt;
				}
			else if(~id[x])//中间块
			{
				node tmp=b[id[x]];
				y.lr+=tmp.lr;
				y.lr+=y.lft*tmp.cnt;
				y.lr+=y.cnt*tmp.rgt;
				y.lft+=tmp.lft;
				y.lft+=y.cnt*gap;
				y.cnt+=tmp.cnt;
			}
			else y.lft+=y.cnt*gap;
		}
	}
	for(int i=0;i<m;++i)if(o[i]^1)
	{
		long long x=ans[i].lr,n=0;char s[19]={};
		if(!x)pc('0');
		for(;x;s[n++]=x%10^'0',x/=10);
		for(;n--;pc(s[n]));pc('\n');
	}
	pc(0);
}
```

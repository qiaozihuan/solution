# P5356 [Ynoi Easy Round 2017] 由乃打扑克

# 思路

依照题意，我们需要一个可以维护区间信息的算法或思想。

这里使用分块。

# 内容

将整个序列分成每块长度为 $\sqrt{n}$ 的块。

首先是修改操作。

判断修改区间在哪几个块内。对于两边的零散非整块部分，直接暴力修改信息即可。修改完后不要忘记更新两侧块的最大值和最小值。

对于中间的整块而言，不需要一个个单点修改，而是给整个块打上标记。此后询问这一部分的每个数的值时，将单点的值加上块的标记大小即可。同样，不要忘记对整块最值信息进行维护。

然后是询问操作。

我们可以使用二分答案的做法。对于每一次求解下标范围为 $l$ 到 $r$ 的第 $k$ 大数，可以二分一个 $mid$，通过判断这段区间内有多少个数小于等于 $mid$ 来判断。

对于零散块，将其临时合并成一个整块，对其排序后扫描求解。

对于中间的整块，可以二分出第一个大于 $mid$ 的数的下标，然后更新答案。 

# 优化

注意到每次二分的值域并不用设为极小值和极大值，而是可以设为在 $l$ 到 $r$ 中间的最小值和最大值。这就是我在上面说为什么要维护每个块内区间最大值和最小值的原因。

不光如此，最大值和最小值还可以辅助帮你判断一个块中小于等于 $mid$ 的数有多少。如果块内最小值大于 $mid$ 就返回 $0$，块内最大值小于或等于 $mid$ 就返回块的长度。

经检验，有显著的优化时间的效果。

# code
```cpp
#include<bits/stdc++.h>
#define int long long
#define push_back(x) emplace_back(x)
#define pii pair<int,int>
namespace AyanamiRei
{
	inline int read()
	{
		int x=0,f=1;
		char c=getchar();
		while(c>'9'||c<'0')
		{
			if(c=='-') f=0;
			c=getchar();
		}
		while(c>='0'&&c<='9')
		{
			x=(x<<3)+(x<<1)+(c-'0');
			c=getchar();
		}
		return f?x:-x;
	}
}
namespace SoryuAsukaRangure
{
	inline void write(int x)
	{
		if(x<0) x=-x,putchar('-');
		if(x>9) write(x/10);
		putchar(x%10+'0');
		return;
	}
}
namespace IkariYue
{
	inline void output(int x)
	{
		SoryuAsukaRangure::write(x);
		putchar('\n');
		return;
	}
}
namespace IkariShinji
{
	inline int max(int x,int y)
	{
		return x>y?x:y;
	}
}
namespace NagisaKaworu
{
	inline int min(int x,int y)
	{
		return x<y?x:y;
	}
}
namespace MariMakinamiIllustious
{
	inline double MAX(double x,double y)
	{
		return x>y?x:y;
	}
}
namespace ShikinamiAsukaRangure
{
	inline double MIN(double x,double y)
	{
		return x<y?x:y;
	}
}
using namespace std;
using namespace AyanamiRei;
using namespace SoryuAsukaRangure;
using namespace IkariYue;
using namespace IkariShinji;
using namespace NagisaKaworu;
using namespace MariMakinamiIllustious;
using namespace ShikinamiAsukaRangure;
constexpr int inf=2e9+5;
constexpr int N=1e5+5;
constexpr int SQN=sqrt(N)+5;
constexpr int the_birthday_of_Asuka=20011204;
mt19937 Asuka(the_birthday_of_Asuka);
int n,m,SZ,len;
int a[N],t[N],bel[N],tag[SQN],st[SQN],ed[SQN],mx[SQN],mn[SQN];
namespace Divide_blocks
{
	void partadd(int l,int r,int p,int x)
	{
		for(int i=l;i<=r;i++)
		{
			a[i]+=x;
		}
		for(int i=st[p];i<=ed[p];i++)
		{
			t[i]=a[i];
			mx[p]=max(mx[p],a[i]+tag[p]);
			mn[p]=min(mn[p],a[i]+tag[p]);
		}
		sort(t+st[p],t+ed[p]+1);
		return; 
	}
	void add(int l,int r,int k)
	{
		int sid=bel[l],eid=bel[r];
		if(sid==eid) partadd(l,r,sid,k);
		else
		{
			partadd(l,ed[sid],sid,k);
			partadd(st[eid],r,eid,k);
			for(int i=sid+1;i<eid;i++)
			{
				tag[i]+=k;
				mx[i]+=k;
				mn[i]+=k;
			}
		}
		return;
	} 
	int partmin(int l,int r,int p)
	{
		int res=inf;
		for(int i=l;i<=r;i++)
		{
			res=min(res,a[i]+tag[p]);
		}
		return res;
	}
	int partmax(int l,int r,int p)
	{
		int res=-inf;
		for(int i=l;i<=r;i++)
		{
			res=max(res,a[i]+tag[p]);
		}
		return res;
	}
	int getmin(int l,int r)
	{
		int sid=bel[l],eid=bel[r];
		if(sid==eid) return partmin(l,r,sid);
		int res=min(partmin(l,ed[sid],sid),partmin(st[eid],r,eid));
		for(int i=sid+1;i<eid;i++)
		{
			res=min(res,mn[i]);
		}
		return res;
	}
	int getmax(int l,int r)
	{
		int sid=bel[l],eid=bel[r];
		if(sid==eid) return partmax(l,r,sid);
		int res=max(partmax(l,ed[sid],sid),partmax(st[eid],r,eid));
		for(int i=sid+1;i<eid;i++)
		{
			res=max(res,mx[i]);
		}
		return res;
	}
	int partcheck(int l,int r,int p,int x)
	{
		if(x<mn[p]) return 0;
		if(x>=mx[p]) return r-l+1;
		int res=0;
		for(int i=l;i<=r;i++)
		{
			if(a[i]+tag[p]<=x) res++;
		}
		return res;
	}
	int check(int l,int r,int x)
	{
		int sid=bel[l],eid=bel[r];
		if(sid==eid) return partcheck(l,r,sid,x);
		int res=partcheck(l,ed[sid],sid,x)+partcheck(st[eid],r,eid,x);
		for(int i=sid+1;i<eid;i++)
		{
			if(x>=mn[i]) res+=upper_bound(t+st[i],t+ed[i]+1,x-tag[i])-t-st[i];
			else if(x>=mx[i]) res+=SZ;
		}
		return res;
	}
	void ask(int L,int R,int k)
	{
		int l=getmin(L,R),r=getmax(L,R),ans=-1;
		while(l<=r)
		{
			int mid=(l+r)>>1;
			if(check(L,R,mid)>=k) ans=mid,r=mid-1;
			else l=mid+1;
		}
		output(ans);
		return;
	}
}
using namespace Divide_blocks;
signed main()
{
	n=read(),m=read();
	SZ=sqrt(n);
	for(int i=1;i<=n;i++)
	{
		a[i]=read();
		t[i]=a[i]; 
		bel[i]=(i-1)/SZ+1;
	}
	for(int i=1;i<=bel[n];i++)
	{
		st[i]=ed[i-1]+1;
		ed[i]=min(ed[i-1]+SZ,n);
	}
	for(int i=1;i<=bel[n];i++)
	{
		mx[i]=-inf,mn[i]=inf;
		for(int j=st[i];j<=ed[i];j++)
		{
			mx[i]=max(a[j],mx[i]);
			mn[i]=min(a[j],mn[i]);
		}
		sort(t+st[i],t+ed[i]+1);
	} 
	while(m--)
	{
		int opt,l,r,k;
		opt=read(),l=read(),r=read(),k=read();
		if(opt==2) add(l,r,k);
		else ask(l,r,k);
	}
	return 0;
}
```

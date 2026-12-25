因为$leafytree$支持区间分裂与合并，因此所有$FHQ$能做的题$leafytree$也能做。

至于这道题，肯定是直接提取区间，然后打上反转标记后合并即可。

那么问题在于$merge$和$split$的写法。

$merge$的写法看似复杂，其实十分简单。可以按照$leafytree$的$maintain$的写法魔改$FHQ$的$merge$。这里我们分以下几种情况分类讨论。

1. $\min\{sz[u],sz[v]\}\ge \frac{\alpha}{1-\alpha}\max\{sz[u],sz[v]\}$:
这种情况我们发现直接新建一个节点，然后将$u$和$v$接在下面，整棵树仍然平衡。

接下来的$2$种情况默认$sz[u]\ge sz[v]$，$sz[u]<sz[v]$的对称写一下即可。

2.$sz[lson[u]]\ge \alpha(sz[u]+sz[v])$:

我们发现，如果将$rson[u]$和$v$合并，这棵树和左边的$lson[u]$两棵树满足第一种情况。

3.其他情况:

这时候我们将$rson[u]$拆开形成左右两棵子树，然后我们分别将这两棵子树和$lson[u]$以及$v$分别合并，然后再做判断。可以知道，这样进行一次操作后，左右两棵树的相对大小差会减小(至于多少就有点难算)。

经过某种神秘的证明，可以得到它的时间复杂度为稳定$\log(\frac{\max\{sz[u],sz[v]\}}{\min\{sz[u],sz[v]\}})$的。这个复杂度证明非常奇妙，因此论文内并没有证明。

$split$与$FHQ$的一模一样。复杂度为$O(sz[u])$。

这是一个稳定复杂度的算法，在树很平衡的情况下速度极快。

代码:

```cpp
#include<bits/stdc++.h>
#define Rep(i,a,b) for(register int i=(a);i<=(b);++i)
#define Repe(i,a,b) for(register int i=(a);i>=(b);--i)
#define pb push_back
#define mp make_pair
#define eb emplace_back
#define ef emplace_front
#define ob pop_back
#define of pop_front
#define Chkmax(a,b) a=a>b?a:b
#define Chkmin(a,b) a=a<b?a:b
typedef unsigned long long uint64;
typedef unsigned int uint32;
typedef long long ll;

using namespace std;

namespace IO
{
    const uint32 Buffsize=1<<15,Output=1<<23;
    static char Ch[Buffsize],*S=Ch,*T=Ch;
    inline char getc()
    {
        return((S==T)&&(T=(S=Ch)+fread(Ch,1,Buffsize,stdin),S==T)?0:*S++);
    }
    static char Out[Output],*nowps=Out;
    
    inline void flush(){fwrite(Out,1,nowps-Out,stdout);nowps=Out;}

    template<typename T>inline void read(T&x)
    {
        x=0;static char ch;T f=1;
        for(ch=getc();!isdigit(ch);ch=getc())if(ch=='-')f=-1;
        for(;isdigit(ch);ch=getc())x=x*10+(ch^48);
        x*=f;
    }

    template<typename T>inline void write(T x,char ch='\n')
    {
        if(!x)*nowps++='0';
        if(x<0)*nowps++='-',x=-x;
        static uint32 sta[111],tp;
        for(tp=0;x;x/=10)sta[++tp]=x%10;
        for(;tp;*nowps++=sta[tp--]^48);
        *nowps++=ch;
    }
}
using namespace IO;

inline void file()
{
#ifndef ONLINE_JUDGE
    FILE*DSA=freopen("water.in","r",stdin);
    FILE*SDU=freopen("water.out","w",stdout);
#endif
}

const int MAXN=1e5+7;

static int n,m;

void init(){read(n),read(m);}

namespace leafy_tree
{
	const double alp=1-sqrt(2)/2,lim=(1-2*alp)/(1-alp),spl=alp/(1-alp);
	const int NODE=2e5+7;
	static int sz[NODE],nm[NODE],son[NODE][2],rt,e,rev[NODE],sta[NODE],fa[NODE];

	void refresh(int h){if(son[h][1]){sz[h]=sz[son[h][0]]+sz[son[h][1]];}}

	void make_tree(int&h,int l,int r)
	{
		h=++e;
		if(l==r){sz[h]=1,nm[h]=l;return;}
		int mid=(l+r)>>1;
		make_tree(son[h][0],l,mid);
		make_tree(son[h][1],mid+1,r);
		refresh(h);
	}

	void pushdown(int h)
	{
		if(son[h][0]&&rev[h])
		{
			swap(son[h][0],son[h][1]);
			rev[son[h][0]]^=1,rev[son[h][1]]^=1;
			rev[h]=0;
		}
	}

	inline int newnode(){return sta[e--];}

	inline void del(int u)
	{
		fa[son[u][0]]=fa[son[u][1]]=0;
		nm[u]=fa[u]=son[u][0]=son[u][1]=rev[u]=sz[u]=0;
		sta[++e]=u;
	}

	int merge(int u,int v)
	{
		if(!u||!v)return u|v;
		pushdown(u),pushdown(v);
		
		if(sz[u]>=sz[v]&&sz[v]>=sz[u]*spl||sz[v]>=sz[u]&&sz[u]>=sz[v]*spl)
		{
			register int cur=newnode();
			son[cur][0]=u,son[cur][1]=v;
			refresh(cur);
			return cur;
		}
		if(sz[u]>=sz[v])
		{
			pushdown(u);
			register int ls=son[u][0],rs=son[u][1];
			del(u);
			if(sz[ls]>=alp*(sz[ls]+sz[rs]+sz[v]))
				return merge(ls,merge(rs,v));
			else
			{
				pushdown(rs);
				register int lls=son[rs][0],rrs=son[rs][1];
				del(rs);
				return merge(merge(ls,lls),merge(rrs,v));
			}
		}
		else
		{
			pushdown(v);
			register int ls=son[v][0],rs=son[v][1];
			del(v);
			if(sz[rs]>=alp*(sz[u]+sz[ls]+sz[rs]))
				return merge(merge(u,ls),rs);
			else
			{
				pushdown(ls);
				register int lls=son[ls][0],rrs=son[ls][1];
				del(ls);
				return merge(merge(u,lls),merge(rrs,rs));
			}
		}
	}

	typedef pair<int,int>PII;

	PII split(int h,int x)
	{
		if(!x)return mp(0,h);
		if(!son[h][0])return mp(h,0);
		register PII y;
		pushdown(h);
		int ls=son[h][0],rs=son[h][1];
		del(h);
		if(sz[ls]>=x)
		{
			y=split(ls,x);
			return mp(y.first,merge(y.second,rs));
		}
		else
		{
			y=split(rs,x-sz[ls]);
			return mp(merge(ls,y.first),y.second);
		}
	}

	void dfout(int u)
	{
		pushdown(u);
		if(son[u][0])dfout(son[u][0]),dfout(son[u][1]);
		else write(nm[u],' ');
	}

	inline void reverse(int l,int r)
	{
		register PII y,z;
		y=split(rt,l-1);
		z=split(y.second,r-l+1);
		rev[z.first]^=1;
		rt=merge(y.first,merge(z.first,z.second));
	}
}
using namespace leafy_tree;

inline void solve()
{
	make_tree(rt,1,n),e=0;
	static int l,r;
	Rep(i,1,m)
	{
		read(l),read(r);
		reverse(l,r);
	}
	dfout(rt);
	flush();
}

int main()
{
	file();
    init();
    solve();
    return 0;
}
```

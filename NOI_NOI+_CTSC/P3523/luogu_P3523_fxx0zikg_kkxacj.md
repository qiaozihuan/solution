#### 前言

十分好的题，使我的大脑旋转。

#### 思路

首先一个很显然的是，如果在时间为 $x$ 时能够完成任务，那么在时间为 $x+1$ 时一定行，所以可以考虑二分解决时间。

在二分一个时间后，我们考虑在树上跑 dp，容易发现，如果我在 $u$ 的子树 $v$ 里面选了个点，这个点很有可能覆盖其它不属于 $v$ 子树的点，即可以到 $u$ 之后进入其它子树或继续向上。

我们可以记 $f_{i,j}$ 表示子树 $i$ 选了 $j$ 个点，然后是否需要其它点帮助，如果 $f_{i,j} \ge 0$，表示 $i$ 到最深的一个未覆盖点的距离为这么多，否则为负就是说还可以覆盖与 $i$ 距离不超过 $f_{i,j}$ 的点，由于时间可能为 $0$，我们额外判一下如果 $f_{i,j} = \infin$ 就是整个子树都没有需要覆盖的点。

一个很显然的是在确定了 $i,j$，$f_{i,j}$ 的值越小越好，这里由于可以优化我就不细讲这个的转移了。

随便想想就会发现，$j$ 这一维是不需要的，显然我们优先要 $j$ 小的，其次是值小的，这是因为 $j$ 小我**可以在这里放一个点使得值变为最小**，所以我们只需要记 $f_i$ 和 $g_i$ 分别存染了几个点和最远的一个需要覆盖但未覆盖的点到 $i$ 的距离，当然如果为负数就是下面的一个覆盖点可以走到上面来覆盖其它点。

转移的时候有这几种情况：

1. 其中一个子树里的点可以把其它子树里的未覆盖点都覆盖了，这时直接令 $f_u$ 等与子树 $f_v$ 和，然后 $g_u$ 等于 $g_v$ 的最小值。
2. 不满足上诉条件且最大的未覆盖点距离到 $u$ 为 $mid$ 了，此时必须用一次了，$f_u$ 额外加一，$g_u = -mid$。
3. 其它情况，这时直接令 $f_u$ 等与子树 $f_v$ 和，然后 $g_u$ 等于 $g_v$ 的最大值。

当然最后要注意细节，没有需要覆盖的点要给值设为一个特殊值，还有就是到根节点时如果有需要覆盖的就必须覆盖了，因为没有其它点了。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],top,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++top]=48+x%10;while(top) pc(stk[top--]);}
}
using namespace IO;
const int N = 3e5+10;
int n,m,x,y,a[N],head[N],cnt,l,r,mid,o,f[N],g[N],sum[N],siz[N];
struct w
{
	int to,nxt;
}b[N<<1];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
} 
void dfs(int x,int y)
{
	int mx = -1e7,mi = 1e7; siz[x] = a[x]; f[x] = 0,g[x] = -1e7;
	if(a[x]) mx = 0;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{
			dfs(b[i].to,x),siz[x] += siz[b[i].to];
			if(siz[b[i].to]) mx = max(mx,g[b[i].to]+1);
			f[x] += f[b[i].to],mi = min(mi,g[b[i].to]+1);
		}
	if(mx == mid) f[x]++,g[x] = -mid,siz[x] = 0;
	else if(mi+mx <= 0 && mi != -1e7) g[x] = mi,siz[x] = 0;
	else
	{
		g[x] = mx;
		if(a[x] == 1 && x == 1) f[x]++;
		else if(g[x] > 0 && x == 1) f[x]++;
	}
//	cout<<x<<" "<<f[x]<<" "<<g[x]<<" "<<siz[x]<<endl;
}
signed main()
{
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	read(n),read(m);
	for(int i = 1;i <= n;i++) read(a[i]);
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	l = 0,r = n;
	while(l <= r)
	{
		mid = ((l+r)>>1); 
		dfs(1,0);
		if(f[1] <= m) o = mid,r = mid-1;
		else l = mid+1;
	}
	print(o); flush();
	return 0;
}
```

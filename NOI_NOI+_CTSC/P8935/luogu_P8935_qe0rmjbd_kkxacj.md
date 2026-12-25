#### 思路

根据题意，由于 $x$ 必须被切，所以所有 $1$ 到 $x$ 路径上的点除了 $x$ 都要比 $x$ 早切，而且每一个点 $i$，它的切割时间必须晚于子树内所有点的切割时间。

我们考虑定义 $f_{i,j}$ 表示仅考虑 $i$ 子树切 $j$ 次方案数，考虑合并是 $f_{i,j+z} = f_{i,j}\times f_{son_i,z}\times \binom{j+z}{j} $，即保证两边的顺序下给它们分配顺序，最后 $f_{i,j+1}\gets f_{i,j}$ 表示在最后放了一个 $i$，容易做到 $n^2$，就每次枚举子树大小。

然后我们考虑把 $1$ 到 $x$ 这些点拎出来单独跑，显然这条链的切割顺序是确定的（按深度从大到小），我们记链上每个点的下一个为 $nxt_i$，考虑 $g_{i,j}$ 表示考虑点 $nxt_i$ 子树外的点（要是没有就是考虑了整颗子树），有  $j$ 个点比 $i$ 先切割的方案数。对于点 $i$ 可以考虑选或不选，不选就是 $g_{fa_i,j} \to  g_{i,j}$，否则就是 $g_{fa_i,j} \le g_{i,k},k \le j$，因为上一次切的一定比 $i$ 晚，那么比它早的肯定是一个前缀比 $i$ 早，这里可以直接前缀和优化做到 $n^2$。

最后就是加上不是 $nxt_i$ 子树的，这些只要满足在 $i$ 之前切就好了，与其它独立（因为只要在 $i$ 之前一定也比 $i$ 的祖先先切），所以就是 $g_{i,j+z} = g_{i,j}\times f_{son_i,z}\times \binom{j+z}{z}$，最后答案显然是 $g_{x,k-1}$。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 510,mod = 1e9+7;
int n,m,K,x,y,S,S1,head[N],siz[N],siz1[N],cnt,fa[N],F[N],G[N],C[N][N],f[N][N],g[N][N],T[N],cnt1,v[N];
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
inline void Mod(int &x,int y){ x += y; if(x >= mod) x -= mod; }
void dfs(int x,int y)
{
	fa[x] = y;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
			dfs(b[i].to,x);
}
void dfs1(int x,int y)
{
	f[x][0] = g[x][0] = 1;
	for(int i = head[x];i;i = b[i].nxt)
		if(b[i].to != y)
		{
			dfs1(b[i].to,x);
			if(!v[b[i].to])
			{
				for(int j = 0;j <= siz1[x];j++) F[j] = g[x][j],g[x][j] = 0;
				for(int j = 0;j <= siz1[x];j++)
					for(int z = 0;z <= siz[b[i].to];z++)
						Mod(g[x][j+z],F[j]*f[b[i].to][z]%mod*C[j+z][j]%mod);
				siz1[x] += siz[b[i].to];
			}
			for(int j = 0;j <= siz[x];j++) F[j] = f[x][j],f[x][j] = 0;
			for(int j = 0;j <= siz[x];j++)
				for(int z = 0;z <= siz[b[i].to];z++)
					Mod(f[x][j+z],F[j]*f[b[i].to][z]%mod*C[j+z][j]%mod);
			siz[x] += siz[b[i].to];
		} siz[x]++;
	for(int i = siz[x];i >= 1;i--) Mod(f[x][i],f[x][i-1]);
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(K),read(m); C[0][0] = 1;
	for(int i = 1;i <= n;i++)
	{
		C[i][0] = 1;
		for(int j = 1;j <= i;j++)
			Mod(C[i][j],C[i-1][j-1]+C[i-1][j]);
	}
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	dfs(1,0); x = m;
	while(x != 1) T[++cnt1] = x,x = fa[x]; T[++cnt1] = 1;
	for(int i = 1;i <= cnt1;i++) v[T[i]] = 1;
	dfs1(1,0); 
	for(int i = 0;i <= siz1[1];i++) G[i] = g[1][i]; S = siz1[1];
	for(int i = cnt1-1;i >= 1;i--)
	{
		S1 = 0;
		if(i == 1) 
		{
			S1 = 0;
			for(int j = S;j >= 0;j--)  Mod(S1,G[j]),G[j] = S1;
		}
		else
		{
			for(int j = S;j >= 0;j--) Mod(S1,G[j]),Mod(G[j],S1);
		}
		for(int j = 0;j <= S;j++) F[j] = G[j],G[j] = 0;
		for(int j = 0;j <= S;j++)
			for(int z = 0;z <= siz1[T[i]];z++)
				Mod(G[j+z],F[j]*g[T[i]][z]%mod*C[j+z][z]%mod);
		S += siz1[T[i]];
	}
	print(G[K-1]),pc(' ');
	flush(); 
	return 0;
}
```

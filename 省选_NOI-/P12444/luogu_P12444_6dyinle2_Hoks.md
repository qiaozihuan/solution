## 前言
比较 tricky 的 dp 题。

同 trick 题：[P6326 Shopping](https://www.luogu.com.cn/problem/P6326)（要不是写过这个猫猫还真想不到）。
## 思路分析
直接来尝试暴力的设计 $f_{i,j}$ 表示 $i$ 这个子树用了 $j$ 的钱能得到的最大积极性。

然后你发现在合并的时候要把父亲的背包和每个子节点都合并过去，而且合并背包这个东西是 $O(m^2)$ 的。

这样总的复杂度就会是 $O(nm^2)$，无法通过本题。

优化点也自然就是在避免合并背包。

我们考虑把树拍成 dfn 序列，因为一个子节点如果要发钱父亲节点一定要发钱，所以我们考虑在 dfn 序上从小到大的转移。

此时我们需要考虑一个点从其兄弟节点并过来的贡献，复杂度还是 $O(nm^2)$。

考虑到对于一个点 $u$，如果选了他就可以继续在他的子树里转移，如果不选他那么只能去兄弟子树转移，所以我们不妨直接把他的贡献扔到对应的位置上去。

通过这个方法我们把每次的枚举变成了一次后置的转移（相当于合并了大量转移），复杂度变为 $O(nm)$。

具体的，对于点 $u$，设其 dfn 序为 $dfn_u$，其子树大小为 $si_u$，那么选择他则往 $dfn_u+1$ 转移，否则往 $dfn_u+si_u+1$ 转移。
## 代码
写完这题建议去看看 shopping 那题，很深刻。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define ls (p<<1)
#define rs (ls|1)
using namespace std;
const int N=5e3+10,M=2,V=1e6,INF=1e18;
int n,m,cnt,a[N],b[N],f[N][N<<1],dfn[N],ed[N],id[N];vector<int>e[N];
namespace Fast_IO
{
	static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
	#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
	inline int read()
	{
		int x(0),t(1);char fc(getchar());
		while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
		while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
		return x*t;
	}
	inline void flush(){fwrite(out,1,length,stdout);length=0;}
	inline void put(char c){if(length==9999999) flush();out[length++]=c;}
	inline void put(string s){for(char c:s) put(c);}
	inline void print(int x)
	{
		if(x<0) put('-'),x=-x;
		if(x>9) print(x/10);
		put(x%10+'0');
	}
	inline bool chk(char c) { return !(c=='?'||c=='<'||c=='='||c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
	inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
	inline void rd(char s[],int&n)
	{
		s[++n]=getchar();
		while(chk(s[n])) s[n]=getchar();
		while(ck(s[n])) s[++n]=getchar();
		n--;
	}
}
using namespace Fast_IO;
inline void dfs(int u)
{
	dfn[u]=++cnt;id[cnt]=u;
	for(auto v:e[u]) dfs(v);
	ed[u]=cnt;
}
inline void solve()
{
	n=read(),m=read();memset(f,-0x3f,sizeof f);
	for(int i=2;i<=n;i++) e[read()].emplace_back(i);
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++) b[i]=read();dfs(1);
	f[1][0]=0;
	for(int i=1;i<=n;i++)
	{
		int u=id[i];
		for(int j=0;j<=m;j++)
		{
			f[ed[u]+1][j]=max(f[ed[u]+1][j],f[i][j]);
			f[i+1][j+1]=max(f[i+1][j+1],f[i][j]);
			f[i+1][j+b[u]]=max(f[i+1][j+b[u]],f[i][j]+a[u]);
		}
	}print(*max_element(f[n+1],f[n+1]+m+1));
}
signed main()
{
	int T=1;
	// T=read();
	while(T--) solve();
	genshin:;flush();return 0;
}
```

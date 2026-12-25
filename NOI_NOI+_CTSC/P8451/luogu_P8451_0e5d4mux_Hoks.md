## 前言
比较好玩的题了，只不过有个点有点烦。

广告：[串串博客](https://www.luogu.com.cn/article/dv6dig1o)。
## 思路分析
不难发现题面是想让我们实现可持久化 ACAM。

但是就他这个数据范围，正常的 ACAM 空间都要炸飞了，更别说可持久化。

不难发现题面里没写**强制在线**，而知周所众的是：
> **没有强制在线的可持久化不是可持久化。**

考虑离线怎么做。

首先肯定是要对所有串建出 ACAM，求出 fail 树。

但是题目这个操作是挂在另一个操作下的，貌似不太好做？

这不就是树形结构了吗。

考虑对操作造出一颗树，那么题意就变成了如何维护加字符串，删字符串，查询出现次数。

~~其实如果只有这一部分的话是可以在线做的。~~

考虑加字符串即为 fail 树上的子树加，删与其对应即为加负数，查询即为单点查询权值。

然后就愉快的做完了？

**当心空间问题！**

尤其是喜欢用 `string` 的，注意不要采用 `s=" "+s` 这种语句。

因为其内部实现为复制一遍再加，会导致内存爆炸。

换 `vector<char>` 就过了。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+10,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,m,cnt,a[N/2],fa[N/2],len[N/2],dfn[N],ed[N],ans[N/2];char t[N];
vector<int>e[N],g[N/2];vector<char>s[N/2];
struct ACAM
{
	int t[N][26],nxt[N];int tot=0;int c[N],n;
	inline void mdf(int x,int v){for(;x<=n;x+=x&-x) c[x]+=v;}
    inline int query(int x){int res=0;for(;x;x-=x&-x) res+=c[x];return res;}
    inline void mdf(int l,int r,int v){mdf(l,v),mdf(r+1,-v);}
	inline void insert(char s[],int n)
	{
		int u=0;
		for(int i=1;i<=n;i++){if(!t[u][s[i]-'a']) t[u][s[i]-'a']=++tot;u=t[u][s[i]-'a'];}
	}
	inline void dfs(int u){dfn[u]=++cnt;for(auto v:e[u]) dfs(v);ed[u]=cnt;}
	inline void modify(int x,int v)
	{
		int u=0;
		for(int i=1;i<=len[x];i++) u=t[u][s[x][i]-'a'];
		mdf(dfn[u],v);mdf(ed[u]+1,-v);
	}
	inline int ask(int x)
	{
		int u=0,ans=0;
		for(int i=1;i<=len[x];i++) u=t[u][s[x][i]-'a'],ans+=query(dfn[u]);
		return ans;
	}
	inline void build()
	{
		queue<int>q;
		for(int i=0;i<26;i++) if(t[0][i]) nxt[t[0][i]]=0,q.push(t[0][i]);
		while(!q.empty())
		{
			int u=q.front();q.pop();e[nxt[u]].emplace_back(u);
			for(int i=0;i<26;i++)
				if(t[u][i]) nxt[t[u][i]]=t[nxt[u]][i],q.push(t[u][i]);
				else t[u][i]=t[nxt[u]][i];
		}dfs(0);n=cnt;
	}
}ac;
namespace Fast_IO
{
    inline int read()
    {
        int x(0),t(1);char fc(getchar());
        while(!isdigit(fc)&&fc!=-1){if(fc=='-') t=-1;fc=getchar();}
        while(isdigit(fc)&&fc!=-1) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
        if(fc==-1) exit(0);return x*t;
    }
    inline void print(int x)
    {
        if(x<0) putchar('-'),x=-x;
        if(x>9) print(x/10);
        putchar(x%10+'0');
    }
    inline bool chk(char c) { return !(c>='a'&&c<='z'); }
    inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1; }
    inline void rd(char s[],int&n)
    {
        s[++n]=getchar();
        while(chk(s[n])) s[n]=getchar();
        while(ck(s[n])) s[++n]=getchar();
        n--;
    }
}
using namespace Fast_IO;
void dfs(int u)
{
	if(a[u]==1) ac.modify(u,1);
	if(a[u]==2) ans[u]=ac.ask(u);
	for(auto v:g[u]) dfs(v);
	if(a[u]==1) ac.modify(u,-1);
}
signed main()
{
	n=read();
	for(int i=1;i<=n;i++)
	{
		a[i]=read(),fa[i]=read();g[fa[i]].emplace_back(i);
		rd(t,len[i]);s[i].emplace_back(' ');for(int j=1;j<=len[i];j++) s[i].emplace_back(t[j]);
		if(a[i]==1) ac.insert(t,len[i]);
	}ac.build();dfs(0);for(int i=1;i<=n;i++) if(a[i]==2) print(ans[i]),puts("");
	return 0;
}
```

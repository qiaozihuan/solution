## 前言
这题还算比较简单的 ACAM+dp 吧，只是输出方案有点折磨了。

广告：[串串博客](https://www.luogu.com.cn/article/dv6dig1o)。
## 思路分析
首先因为是多模匹配，考虑先建出 ACAM，求出 fail 指针。

接着考虑如何处理题目中的计数问题，考虑 dp。

貌似 dp 的空间会炸飞？

发现 $n\le10$，考虑状压。

设计 $dp_{i,j,k}$ 表示已经填了 $i$ 位，ACAM 上跑到了状态 $j$，已用字符串状态为 $k$ 的方案数。

其中 $k$ 的值域即为 $[0,2^n-1]$。

那么再完善下 ACAM 部分，插入一个字符串后在他的结尾打标记表示这个状态包含这个编号的字符串。

那么在求 fail 指针的时候传下 fail 的标记和当前节点的标记或下就行了。

接着考虑下这个 dp 怎么转移，假设枚举到的字符为 $c$，或上当前状态标记后状态为 $k'$。
$$dp_{i,\delta(j,c),k'}=dp_{i,j,k}$$
实际转移的时候累加一下就行了。

因为最后可能停在任何一个位置上，所以要遍历一遍 ACAM 的所有状态累加下答案。

这块都还非常简单，可以先去码一下，交的话是能有 $50$ 分。

接着考虑如何输出方案，考虑 dfs。

在 dfs 是用类似前面 dp 转移时的状态进行跑，并给每个这样的状态打标记代表是否访问与是否可行。

最后再跑一遍输出答案即可。

空间如果不是很紧的话建议多开点防止炸光。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=110,INF=0x3f3f3f3f3f3f3f3f,mod=998244353;
int l,n,m,mx,ans,f[N][N][1024],a[N];char s[N];
bool mp[N][N][1024],ff[N][N][1024];
struct ACAM
{
	struct node{int nxt,ed,mp[26];}t[N*N];int tot=0;
	inline void insert(char s[],int n,int id)
	{
		int u=0;
		for(int i=1;i<=n;i++){if(!t[u].mp[s[i]-'a']) t[u].mp[s[i]-'a']=++tot;u=t[u].mp[s[i]-'a'];}
		t[u].ed|=(1<<id);
	}
	inline void build()
	{
		queue<int>q;
		for(int i=0;i<26;i++) if(t[0].mp[i]) t[t[0].mp[i]].nxt=0,q.push(t[0].mp[i]);
		while(!q.empty())
		{
			int u=q.front();q.pop();t[u].ed|=t[t[u].nxt].ed;
			for(int i=0;i<26;i++)
				if(t[u].mp[i]) t[t[u].mp[i]].nxt=t[t[u].nxt].mp[i],q.push(t[u].mp[i]);
				else t[u].mp[i]=t[t[u].nxt].mp[i];
		}
	}
}ac;
namespace Fast_IO
{
    static char buf[1000000],*paa=buf,*pd=buf;
    #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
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
bool dfs(int x,int y,int z)
{
	if(x==l) return mp[x][y][z]=1,ff[x][y][z]=z==mx;
	bool p=0;if(mp[x][y][z]) return ff[x][y][z];mp[x][y][z]=1;
	for(int i=0;i<26;i++) p|=dfs(x+1,ac.t[y].mp[i],z|ac.t[ac.t[y].mp[i]].ed);
	return ff[x][y][z]=p;
}
void make(int x,int y,int z)
{
	if(!ff[x][y][z]) return ;
	if(x==l)
	{
		for(int i=1;i<=l;i++) putchar(a[i]+'a') ;
		return puts(""),void();
	}
	for(int i=0;i<26;i++) a[x+1]=i,make(x+1,ac.t[y].mp[i],z|ac.t[ac.t[y].mp[i]].ed) ;
}
signed main()
{
	l=read(),n=read();f[0][0][0]=1;mx=(1<<n)-1;
	for(int i=1;i<=n;i++) m=0,rd(s,m),ac.insert(s,m,i-1);ac.build();
	for(int i=0;i<l;i++)
		for(int j=0;j<=ac.tot;j++)
			for(int k=0;k<=mx;k++)
				if(f[i][j][k])
					for(int c=0;c<26;c++)
						f[i+1][ac.t[j].mp[c]][k|ac.t[ac.t[j].mp[c]].ed]+=f[i][j][k];
	for(int i=0;i<=ac.tot;i++) ans+=f[l][i][mx];
	if(ans>42) print(ans);
	else print(ans),puts(""),dfs(0,0,0),make(0,0,0);
	return 0;
}
```

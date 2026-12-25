## 前言
感觉，第一篇题解说的挺对的，这种题的确很套路。

这个题目就比较坑，就算会了正解也要分类讨论就很烦。

广告：[串串博客](https://www.luogu.com.cn/article/dv6dig1o)。

类似题目：

[P3502 [POI2010] CHO-Hamsters](https://www.luogu.com.cn/problem/P3502)。

[SP1676 GEN - Text Generator](https://www.luogu.com.cn/problem/SP1676)。

[CF696D Legen...](https://www.luogu.com.cn/problem/CF696D)。

（这三题个人认为难度单增，这题貌似最难？）
## 思路分析
简要题意：
> - 用给定的 $n$ 个字符串拼成长度为 $l$ 的串，且其中不出现另外给定的 $m$ 个字符串的方案数。
> - $n,m\le50,l\le10^8$。

发现是给定的 $m$ 个串不能出现即为多模匹配，考虑对于这 $m$ 个字符串建出 ACAM，给末尾打上标记，再在 fail 树建出来的时候传一下标记。

然后考虑怎么计算方案数。

由于是计数问题，且 $n,m$ 不大，直接考虑跑暴力 dp。

套路地设计 $dp_{i,j}$ 表示填了 $i$ 位，在 ACAM 上跑到状态 $j$ 时的方案数。

转移的时候考虑大力，尝试每个字符串往下转移。

具体的，对于字符串 $s_k$，尝试在 ACAM 上从 $j$ 状态开始跑，如果没有碰到过任何一个状态有标记，那么就返回最后的状态，否则就不能转移。

假设最后返回的状态为 $x$，那么转移方程式即为：
$$dp_{i+|s_k|,x}=dp_{i,j}$$

转移的时候记得累加一下和就行了。

最后的答案就是 $\sum\limits^{tot}_{i=1}dp_{l,n}$。

$tot$ 表示 ACAM 中的状态数，后面同。

理由也很简单，最后可能停留在 ACAM 上的任意一个点上。

这样就可以喜提 $60$ 了，强烈建议先去写了再看下面的篇章。

接着考虑怎么优化，套路的想到把 ACAM 上的一个状态看做一个点，把走 $1$ 步的方案数的邻接矩阵 $base$ 处理出来后 $base^l$ 表示走 $l$ 步的方案数。

那这样的话最后的答案就 $\sum\limits^{tot}_{i=1}res_{0,i},res=base^l$。

接着考虑怎么构造矩阵 $base$，发现题目中给定的 $n$ 个字符串长度可能为 $2$，考虑把矩阵长宽放大 $2$ 倍，等分为 $4$ 份原矩阵后。

其中左上角即为长度为 $1$ 的字符串转移矩阵，右上角即为长度为 $2$ 的字符串转移矩阵，左下角即为单位矩阵，而右下角为空。

这样拼接长度为 $2$ 的单词的状态就会转移到原矩阵中。

**P.S.：如果你的 ACAM 和我一样点是从 $0$ 开始编号的，记得在给矩阵赋初值的时候 $+1$，具体位置可以见代码中注释处。**

因为题目中没给矩阵快速幂的样例，所以这里提供一组数组：
```cpp
6 2 101
sy
xq
wq
ho
ks
f
syxqwq
hoks
610205411
```
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=210,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,m,l,le,ans,mx,len[N],dp[N][N];char s[N][N],t[N];
struct ACAM
{
	struct node{int nxt,ed,v[26];}t[N];int tot=0;
	inline void insert(char s[],int n)
	{
		int u=0;
		for(int i=1;i<=n;i++){if(!t[u].v[s[i]-'a']) t[u].v[s[i]-'a']=++tot;u=t[u].v[s[i]-'a'];}
		t[u].ed=1;
	}
	inline void build()
	{
		queue<int>q;
		for(int i=0;i<26;i++) if(t[0].v[i]) t[t[0].v[i]].nxt=0,q.push(t[0].v[i]);
		while(!q.empty())
		{
			int u=q.front();q.pop();t[u].ed|=t[t[u].nxt].ed;
			for(int i=0;i<26;i++)
				if(t[u].v[i]) t[t[u].v[i]].nxt=t[t[u].nxt].v[i],q.push(t[u].v[i]);
				else t[u].v[i]=t[t[u].nxt].v[i];
		}
	}
}ac;
struct Matrix
{
	int a[N][N];
	Matrix(){memset(a,0,sizeof a);}
};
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
Matrix mul(Matrix x,Matrix y)
{
	Matrix res;
	for(int i=0;i<=mx;i++)
		for(int j=0;j<=mx;j++)
			for(int k=0;k<=mx;k++)
			{
				res.a[i][j]+=x.a[i][k]*y.a[k][j];
				res.a[i][j]=res.a[i][j]>=mod?res.a[i][j]%mod:res.a[i][j];
			}
	return res;
}
inline Matrix ksm(Matrix x,int y)
{
	Matrix res;for(int i=0;i<=mx;i++) res.a[i][i]=1;
	while(y)
	{
		if(y&1) res=mul(res,x);
		x=mul(x,x);y>>=1;
	}
	return res;
}
int find(char s[],int n,int u)
{
	if(ac.t[u].ed) return -1;
	for(int i=1;i<=n;i++)
	{
		u=ac.t[u].v[s[i]-'a'];
		if(ac.t[u].ed) return -1;
	}return u;
}
signed main()
{
	n=read(),m=read(),l=read();
	for(int i=1;i<=n;i++) rd(s[i],len[i]);
	for(int i=1;i<=m;i++) le=0,rd(t,le),ac.insert(t,le);
	ac.build();
	if(l<=100)
	{
		dp[0][0]=1;
		for(int i=0;i<l;i++)
			for(int j=1;j<=n;j++)
				if(i+len[j]<=l)
					for(int k=0;k<=ac.tot;k++)
					{
						int t=find(s[j],len[j],k);
						if(t!=-1) dp[i+len[j]][t]=(dp[i][k]+dp[i+len[j]][t])%mod;
					}
		for(int k=0;k<=ac.tot;k++) ans=(ans+dp[l][k])%mod;
		print(ans);
	}
	else
	{
		Matrix base;mx=ac.tot;
		for(int i=0;i<=ac.tot;i++) base.a[i+ac.tot+1][i]=1;
		for(int x=0;x<=ac.tot;x++)
			for(int i=1;i<=n;i++)
				if(len[i]==1)
				{
					int y=find(s[i],1,x);
					if(y!=-1) base.a[x][y]++;
				}
				else
				{
					int y=find(s[i],2,x);
					if(y!=-1) base.a[x][y+ac.tot+1]++;mx=(ac.tot<<1)+1;
				}
		Matrix tt=ksm(base,l),t;memset(t.a,0,sizeof t.a);t.a[0][0]=1;t=mul(t,tt);
		for(int pos=0;pos<=ac.tot;pos++) ans=(ans+t.a[0][pos])%mod;
		print(ans);
	}
	return 0;
}
```

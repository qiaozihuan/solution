## 前言
比较简单的 ACAM 题，有关串串的可以见[学习笔记](https://www.luogu.com.cn/article/dv6dig1o)喵。
## 思路分析
题意比较清楚了，不再赘述。

发现题目是个多模匹配，果断想到 ACAM。

接着考虑怎么得到最少需要的单词数。

想到 dp，考虑设计 $dp_i$ 表示覆盖前 $i$ 位文本串的最小代价。

那么可以得到一个很朴素的方程式：

$$dp_i=\min(dp_j+1),(k-1\le j<i)$$

其中转移条件为文本串的 $[k,i]$ 是个模式串。

考虑下这玩意就是区间取 $\max$，所以可以扔个数据结构优化下，比如 ST 表，线段树。

然后整理一遍思路：把文本串扔 ACAM 上跑，然后对于每个跑到的节点 $i$，最小的 $k$ 满足 $[k,i]$ 是个模式串。

发现这个 $k$ 不太好找，考虑处理出 $i$ 的最长后缀模式串长度 $ed_i$，然后直接 $k=i-ed_i+1$。

这个 $ed_i$ 也就非常好处理了，插入的时候尾节点标记下，建 fail 指针的时候再和 fail 指针的 $ed$ 取个 $\max$ 就行了。

这样就完美完成本题了。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=300010,INF=0x3f3f3f3f3f3f3f3f,lim=20;
int n,l,m,dp[N][lim];char s[N],t[N];
struct ACAM
{
	struct node{int nxt,v[26],ed;}t[N];int tot=0;
	inline void insert(char s[],int n,int id)
	{
		int u=0;
		for(int i=1;i<=n;i++){if(!t[u].v[s[i]-'a']) t[u].v[s[i]-'a']=++tot;u=t[u].v[s[i]-'a'];}
		t[u].ed=max(t[u].ed,n);
	}
	inline void build()
	{
		queue<int>q;
		for(int i=0;i<26;i++) if(t[0].v[i]) t[t[0].v[i]].nxt=0,q.push(t[0].v[i]);
		while(!q.empty())
		{
			int u=q.front();q.pop();t[u].ed=max(t[u].ed,t[t[u].nxt].ed);
			for(int i=0;i<26;i++)
				if(t[u].v[i]) t[t[u].v[i]].nxt=t[t[u].nxt].v[i],q.push(t[u].v[i]);
				else t[u].v[i]=t[t[u].nxt].v[i];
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
        while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
        while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
        return x*t;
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
using namespace Fast_IO;//美妙Clion封装的实时模板。
int query(int l,int r)
{
	if(l>r)return INF;
	int k=log2(r-l+1);
	return min(dp[r][k],dp[l+(1<<k)-1][k]);
}
signed main()
{
	n=read(),rd(s,l);
	for(int i=1;i<=n;i++) m=0,rd(t,m),ac.insert(t,m,i);
	ac.build();int u=0;memset(dp,0x3f,sizeof dp);dp[0][0]=0;
	for(int i=1;i<=l;i++)
	{
		u=ac.t[u].v[s[i]-'a'];dp[i][0]=query(i-ac.t[u].ed,i-1)+1;
		for(int j=1;j<lim;j++)
		{
			if(i-(1<<j)+1<0) break;
			dp[i][j]=min(dp[i][j-1],dp[i-(1<<j-1)][j-1]);
		}
	}
	print(dp[l][0]>=INF?-1:dp[l][0]);
	return 0;
}
```

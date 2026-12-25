### 题目大意

对于一个 $n$ 个点 $m$ 条边的简单无向图，定义其合法当且仅当：

- 对于任意一条边 $(x,y)$，与不同于 $x,y$ 的点 $z$，$z$ 必须和 $x,y$ 中至少一个点连边。

现在给你一个 $N$ 个点 $M$ 条边的初始图，你可以进行若干次操作，每次形如删除一条边或加入一条边，求使这个图合法的最小操作数，$1\le N\le 16$。

### 题目分析

首先空图是合法的，特判掉，否则所有点在一个连通块内。

这题的关键在于发现性质：对于任意点 $x,y$，其最短路（边数）$\le 2$。

证明很简单，如果最短路边数大于 $2$，设路径为 $x\rightarrow ...\rightarrow z\rightarrow y$，$x$ 和边 $(z,y)$，$x$ 与 $y,z$ 都无边，非法。

于是我们可以找一个点 $x$，并枚举其他点 $y$ 与 $x$ 的最短路，并按照最短路长度将其他点分为集合 $S_1$ 与 $S_2$，则：

- $x$ 到 $S_1$ 中的所有点都应该有边，否则最短路为 $2$。
- $x$ 到 $S_2$ 中的所有点都没有边，否则最短路为 $1$。
- $S_1$ 中的点到 $S_2$ 中的所有点都必须有边，考虑 $y\in S_1,z\in S_2$，由于有边 $(x,y)$，而 $z$ 和 $x$ 没有边，则 $z$ 和 $y$ 必须有边。
- $S_2$ 内部无边，否则 $x$ 与那条边的端点无边。
- $S_1$ 内部成为子问题。

容易发现 $x$ 与 $S_2$ 可以合并，因为他们之间没边，且和 $S_1$ 的点都有边。

设 $dp_S$ 表示点集为 $S$ 的答案（只考虑 $S$ 内部的边），枚举子集转移，我们需要维护：

- 一个集合 $S$ 内部的边数，只需要从 $S$ 中单独取出一个点 $x$，计算 $x$ 到剩下点的边数即可，可以 $O(n2^n)$，使用位运算精细实现可以做到 $O(2^n)$。
- 两个不交集合 $S$ 到 $T$ 的边数，可以用并集的边数减去各自内部的边数。

这样可以 $O(2^n)$ 预处理， $O(3^n)$ 转移，通过此题。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define OK Ll<=l&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=2e1+5,M=1e5+5,inf=(1LL<<29)-1,mod=998244353;
const ll llf=1e18;
int n,m;
int dp[M],ct[M],Ct[M];
inline bool che(int s,int p){
	return (s>>p-1)&1;
}
int Sta[N];
int Id[M];
inline void Main(){
	n=read(),m=read();
	repm(i){
		int x=read(),y=read();
		Sta[x]|=1<<y-1,Sta[y]|=1<<x-1;
	}
	int now=1;
	repn(i)Id[now]=i,now<<=1;
	int S=(1<<n)-1;
	rep(i,1,S)ct[i]=ct[i-(i&-i)]+1;
	rep(s,1,S){
		int t=s-(s&-s);
		Ct[s]=Ct[t]+ct[Sta[Id[s&-s]]&t];
	}
	rep(s,1,S){
		if(ct[s]<=1)continue;
		dp[s]=Ct[s];
		for(int t=s;t;t=(t-1)&s){
			int cst=(ct[t]*ct[s^t])-(Ct[s]-Ct[t]-Ct[s^t]);
			dp[s]=min(dp[s],cst+Ct[t]+dp[s^t]);
		}
	}
	cout <<dp[S];
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}
```

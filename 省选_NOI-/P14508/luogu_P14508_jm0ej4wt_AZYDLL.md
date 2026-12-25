首先，让我们明确题面：

> 当棋子从位置 $x$ 移动到位置 $x+y$ 时，它会询问 $[x,x+y)$ 是否包含目标位置。同理，当棋子从位置 $x$ 移动到位置 $x-y$ 时，它会询问 $[x-y,x)$ 是否包含目标位置。

两个区间都是左闭右开！

# 思路

注意到往右走 $x$ 格和先往右 $y$ 格再往左 $y-x$ 格本质上是一样的，这类似于最短路，于是对于每个 $i \in [1,V]~(V=\max\{a_i\})$，我们可以用 Dijkstra 求出走 $i$ 格的最小花费，记为 $d_i$。注意这里每个点都对外连 $m$ 条边，整张图是较稠密的，因此要使用朴素 Dijkstra，时间复杂度 $O(V^2)$。

为什么求走 $[1,V]$ 格的最小花费呢？因为 $[1,V]$ 格以内的距离都可能在一步之内实现。然而有些时候将一步拆成多步可获得更少的花费，因此为了避免直接走造成浪费，要先求出 $[1,V]$ 格的最小花费。而超过 $V$ 格的移动就一定需要多步来完成，那么交给 DP 就行了。

注意到当前的最优花费只与可能存在目标位置的区间长度有关，与当前的位置无关。因此设 $f_i$ 表示区间长度为 $i$ 时的最优花费，则 $f_i=\min_{l=1}^{\min(i-1,V)}\{\max(f_l,f_{i-l})+d_i\}$，时间复杂度 $O(nV)$。

为什么呢？

考虑初始时我们在区间的一端（左端和右端本质上是一样的）：

1. 第一步我们走到区间中间的某个位置 $l$，花费为 $d_l$。显然无论用了一步还是多步，我们都可以知道目标位置在 $l$ 的左边还是右边。

3. 若目标位置在 $l$ 的左边，那么接下来在左边寻找答案，花费为 $f_l$；  
若目标位置在 $l$ 的右边，那么接下来在右边寻找答案，花费为 $f_{i-l}$。  
由于要考虑最坏的情况，这里取 $\max(f_l,f_{i-l})$。

那么答案就是 $f_n$，注意判一下无解。

总时间复杂度 $O(TV(n+V))$。

# 代码

```cpp
#include<bits/stdc++.h>
#define MAXN 20005
#define int long long

using namespace std;
namespace FastIO
{
	inline string _rs()
	{
		string str="";
		int ch=getchar();
		while(ch==' ' || ch=='\n' || ch=='\r') ch=getchar();
		while(ch!=' ' && ch!='\n' && ch!='\r' && ch!=EOF){
			str.push_back(ch);
			ch=getchar();
		}
		return str;
	}
	inline void _ws(string a,char b)
	{
		int len=a.size();
		for(int i=0;i<len;i++) putchar(a[i]);
		putchar(b);
		return ;
	}
	inline int _r()
	{
		int flag=1,ans=0,ch=getchar();
		while((ch<'0' || ch>'9') && ch!=EOF){
			if(ch=='-') flag=-1;
			ch=getchar();
		}
		while(ch>='0' && ch<='9'){
			ans=(ans<<1)+(ans<<3)+(ch^48);
			ch=getchar();
		}
		return flag*ans;
	}
	inline void _w(int a,char b)
	{
		if(a<0) a=-a,putchar('-');
		int sta[22],top=0;
		do{
			sta[top++]=a%10;
			a/=10;
		}while(a);
		while(top) putchar(sta[--top]+48);
		putchar(b);
		return ;
	}
}
using namespace FastIO;

int c,T,n,m,Gcdd,V,a[MAXN],b[MAXN],dis[MAXN],vis[MAXN],dp[MAXN];

int gcd(int a,int b)
{
	if(b==0) return a;
	return gcd(b,a%b);
}

void Dijkstra()
{
	for(int i=0;i<MAXN;i++) dis[i]=LONG_LONG_MAX,vis[i]=0;
	dis[0]=0;
	for(int i=0;i<=2*V;i++){
		int p,minn=LONG_LONG_MAX;
		for(int j=0;j<=2*V;j++) if(vis[j]==0 && dis[j]<minn) p=j,minn=dis[j];
		vis[p]=1;
		for(int j=1;j<=m;j++){
			int Npc1=p-a[j],Npc2=p+a[j],Ndis=dis[p]+b[j];
			if(vis[Npc1]==0 && Npc1>=0 && Npc1<=2*V && Ndis<dis[Npc1]) dis[Npc1]=Ndis;
			if(vis[Npc2]==0 && Npc2>=0 && Npc2<=2*V && Ndis<dis[Npc2]) dis[Npc2]=Ndis;
		}
	}
	
	return ;
}

signed main()
{
	c=_r(),T=_r();
	while(T--){
		n=_r(),m=_r();
		Gcdd=a[1],V=0;
		for(int i=1;i<=m;i++) a[i]=_r(),Gcdd=gcd(Gcdd,a[i]),V=max(V,a[i]);
		for(int i=1;i<=m;i++) b[i]=_r();
		if(Gcdd>1){
			_w(-1,'\n');
			continue;
		}
		
		Dijkstra();
		for(int i=2;i<=n;i++){
			dp[i]=LONG_LONG_MAX;
			for(int j=1;j<=min(i-1,V);j++){
				if(dp[j]==LONG_LONG_MAX || dp[i-j]==LONG_LONG_MAX) continue;
				dp[i]=min(dp[i],max(dp[j],dp[i-j])+dis[j]);
			}
		}
		_w(dp[n]==LONG_LONG_MAX ? -1 : dp[n],'\n');
	}
	
	return 0;
}
```

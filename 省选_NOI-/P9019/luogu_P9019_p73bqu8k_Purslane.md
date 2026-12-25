# Solution

显然可以建图，跑全源最短路。但是这么做显然十分搞笑，因为你没有用到“连续线段”的性质。

首先考虑一个最基本的贪心：不妨设 $a \le b$，那么 $a \to b$ 的最短路上不会有编号小于 $a$ 的节点，即经过的点的编号是单调递增的。

同时，如果 $a$ 能用 $k$ 步走到 $b$，则 $\forall a \le i \le b$，都可以从 $a$ 用不超过 $k$ 步走到 $i$。

所以你可以直接倍增求出最短路的长度。

第二问即统计有多少个特殊点满足 $a \le u \le b$，且 $\text{dis}(a,u) + \text{dis}(u,b) = \text{dis}(a,b)$。

接下来需要一点观察。

固定 $(\text{dis}(a,u),\text{dis}(u,b))$ 的 $u$ 是一段区间。显然这样的区间互不重叠。

设 $\text{dis}(a,b) = k$，则 $(\text{dis}(a,u),\text{dis}(u,b))=(x,k-x)$ 的点**一定存在**。

因此我们只需要在倍增的过程中记录使得 $\text{dis}(a,u) \le 2^k$ 的 $u$ 的右端点前缀和值之和，以及 $\text{dis}(u+1,b) \le 2^k$ 的 $u$ 的左端点之和。

时空复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10;
int n,q,pre[MAXN],nxt[MAXN][21],lst[MAXN][21],suml[MAXN][21],sumr[MAXN][21];
int l[MAXN],r[MAXN],t1,t2;
string S;
pair<int,int> query(int l,int r) {
	if(l==r) return {0,pre[l]-pre[l-1]};
	int ans1=1,ans2=0;
	int u=l,oll=l,orr=r;
	roff(i,19,0) if(nxt[u][i]<r) ans1+=(1<<i),ans2+=suml[u][i],u=nxt[u][i];
	roff(i,19,0) if(lst[r][i]>l) ans2-=sumr[r][i],r=lst[r][i];
	return {ans1,ans2+pre[oll]-pre[oll-1]+pre[orr]-pre[orr-1]};
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q>>S,S="&"+S;
	ffor(i,1,n+n) {
		if(S[i]=='L') l[++t1]=i;
		else r[++t2]=i;	
	}	
	cin>>S,S="&"+S;
	ffor(i,1,n) pre[i]=pre[i-1]+S[i]-'0';
	ffor(i,0,19) nxt[n][i]=n,lst[1][i]=1;
	roff(i,n-1,1) {
		nxt[i][0]=nxt[i+1][0];
		while(r[i]<l[nxt[i][0]]) nxt[i][0]--;
		suml[i][0]=pre[nxt[i][0]];
		ffor(j,1,19) nxt[i][j]=nxt[nxt[i][j-1]][j-1],suml[i][j]=suml[i][j-1]+suml[nxt[i][j-1]][j-1];
	}
	ffor(i,1,n) {
		lst[i][0]=lst[i-1][0];
		while(l[i]>r[lst[i][0]]) lst[i][0]++;
		sumr[i][0]=pre[lst[i][0]-1];
		ffor(j,1,19) lst[i][j]=lst[lst[i][j-1]][j-1],sumr[i][j]=sumr[i][j-1]+sumr[lst[i][j-1]][j-1];
	}
	ffor(i,1,q) {
		int u,d;
		cin>>u>>d;
		if(u>d) swap(u,d);
		auto pr=query(u,d);
		cout<<pr.first<<' '<<pr.second<<'\n';	
	}
	return 0;
}
```

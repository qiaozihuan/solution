考虑一个区间的最小众数能是什么。结论：最小众数只能是 $1$ 或者左端点的值。

对于一个区间 $[l,r]$，考虑两端的值 $x=a_l,y=a_r$，那么区间可以被写成 $[x,a_i],[1,a_{i+1}],[1,a_{i+2}],\cdots,[1,a_j],[a_j,y]$。**最小**是个很重要的性质。在上面的表示形式中，容易发现 $1$ 的出现次数很多，而且也很小。除了 $1$，只有 $x$ 能成为最小众数。容易发现，$x$ 作为最小众数的充要条件是，$\min(a_{i+1},a_{i+2},\cdots,a_{j},y)\ge x$。这样可以保证 $x$ 的出现次数严格大于 $1$ 的出现次数，并且在同样出现次数中值最小。

考虑对最小众数 $=x$ 的区间数量计数，记录为 $cnt_x$，最小众数为 $1$ 的可以直接用总区间个数减去 $\sum_{i=2}^{mx} cnt_i$。答案显然就是 $\sum_{i=1}^{mx} icnt_i$。

求出 $cnt_i$，考虑上面写的，要求后面一些 $a_i$ 以及终点 $y$ 的值都大于 $x$，这样应该被合并成若干个连续段。考虑倒序从 $mx$ 求解到 $2$ 的 $cnt_x$。这样连续段不会被拆分，只会被进一步合并。

对值倒序扫描线时，设当前值为 $x$，那么考虑每个连续段（将 $a_i\ge x$ 的所有位置合并成连续段），每个 $a_i$ 都可以有起点 $x$，终点 $y$ 的位置可以直接从后面 $\ge x$ 的位置中任意选。容易将连续段的贡献写成以下形式：

$$\left (\sum_{i=1}^{len}ia_i\right )-\dfrac{(x-1)len(len+1)}{2}$$

考虑对 $\sum ia_i$ 以及 $\sum\dfrac{len(len+1)}{2}$ 分别维护，直接求即可。连续段容易用并查集解决。

时间复杂度 $O(n+A)$。$A=10^6$ 为值域。

```cpp
// Problem: P9461 「EZEC-14」众数 II
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P9461
// Memory Limit: 512 MB
// Time Limit: 1000 ms
// Author: nullptr_qwq
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
#define ll long long
#define pb push_back
#define fi first
#define se second
#define inf 1e9
#define pii pair<int,int>
#define F(i,a,b) for(int i=a;i<=(b);i++)
#define dF(i,a,b) for(int i=a;i>=(b);i--)
#define wh(lzm) while(lzm--)
#define lowbit(x) (x&(-x))
#define HH printf("\n")
#define eb emplace_back
using namespace std;
int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
const int mod=998244353,maxn=1000005;
int qpow(int x,int y){
	if(y<=0) return 1;
	int rt=1;
	for(;y;y>>=1,x=1ll*x*x%mod) if(y&1) rt=1ll*rt*x%mod;
	return rt;
}
void inc(int &x,int y){ x=(x+y>=mod)?(x+y-mod):(x+y); }
void dec(int &x,int y){ x=(x>=y)?(x-y):(x+mod-y); }
void mul(int &x,int y){ x=1ll*x*y%mod; }
int add(int x,int y){ return (x+y>=mod)?(x+y-mod):(x+y); }
int sub(int x,int y){ return (x>=y)?(x-y):(x+mod-y); }
int prod(int x,int y){ return 1ll*x*y%mod; }
void chkmax(int &x,int y){ x=max(x,y); }
void chkmin(int &x,int y){ x=min(x,y); }
int n,a[maxn],num[maxn],mx;
vector<int>g[maxn];
int fa[maxn],sz[maxn],cmh[maxn],sum[maxn];
// cmh = sum i*a[i]
// sum = sum a[i]
int ans,sum1,sum2,tot;
int find(int x){ return fa[x]==x?x:fa[x]=find(fa[x]); }
int S(int x){ return ((1ll*x*(x+1))>>1)%mod;}
void merge(int x,int y){
	x=find(x),y=find(y);
	if(x==y) return;
	dec(sum1,cmh[x]),dec(sum1,cmh[y]);
	dec(sum2,S(sz[x])),dec(sum2,S(sz[y]));
	inc(cmh[x],cmh[y]);
	inc(cmh[x],1ll*sum[y]*sz[x]%mod);
	inc(sum1,cmh[x]);
	inc(sum2,S(sz[x]+sz[y]));
	inc(sum[x],sum[y]);
	fa[y]=x,sz[x]+=sz[y];
}
signed main(){
	n=read();
	F(i,1,n) a[i]=read(),g[a[i]].push_back(i),chkmax(mx,a[i]),inc(tot,a[i]);
	dF(i,mx,2){
		for(int j:g[i]) fa[j]=j,cmh[j]=sum[j]=a[j],sz[j]=1,inc(sum1,a[j]),inc(sum2,1);
		for(int j:g[i]){
			if(j>1&&a[j-1]>=i) merge(j-1,j);
			if(j<n&&a[j+1]>=i) merge(j,j+1);
		}
		num[i]=sub(sum1,1ll*(i-1)*sum2%mod);
	}
	num[1]=((1ll*tot*(tot+1))>>1)%mod;
	F(i,2,mx) dec(num[1],num[i]);
	F(i,1,mx) inc(ans,1ll*i*num[i]%mod);
	cout<<ans;
}
```

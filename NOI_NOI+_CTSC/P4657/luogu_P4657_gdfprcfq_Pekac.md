[P4657](https://www.luogu.com.cn/problem/P4657)

###### Sol

树形 dp。

首先，追逐者遇到的铁球的数量显然不会少于逃亡者遇到的铁球数量。

令 $ss_i$ 表示与 $i$ 相邻的点的权值之和。$\mathcal{O}(n^2v)$ 的 dp 是很简单的。

令 $dp_{i,j,0/1}$ 表示根节点到 $i$ 的路径上，用了 $j$ 次磁铁，当前节点选 / 不选的最大值。转移是简单的。

加上 $\mathcal{O}(n)$ 的枚举根节点，时间复杂度就是 $\mathcal{O}(n^2v)$ 的了。

参考暴力 dp 的定义方式，对其进行优化。令 $f_{i,j,0/1}$ 表示从 $i$ 走到 $i$ 的子树中，用了 $j$ 次磁铁，在 $i$ 处用 / 没用。$g_{i,j,0/1}$ 则表示 $i$ 的子树走到 $i$ 的答案。

则有转移方程：

$f_{u,i,0}=\max\limits_{v\in \{son_u\}}\{f_{v,i,0},f_{v,i,1}\}$，$f_{u,i,1} = \max\limits_{v\in \{son_u\}}\{f_{v,i-1,0},f_{v,i-1,1}\}+ss_u-a_{fa}$。

$g_{u,i,0}=\max\limits_{v\in \{son_u\}}\{g_{v,i,0},g_{v,i,1}\}$，$g_{u,i,1}=\max\limits_{v\in \{son_u\}}\{g_{v,i-1,0}-a_v,g_{v,i-1,1}-a_v\}+ss_u$。

然后考虑怎么统计答案。

由于直接统计可能会导致路径重复，可以在转移时统计答案。具体地，可以使 $ans$ 对 $\max(f_{v,i,0},f_{v,i,1})+\max(g_{u,j,0},g_{u,j,1})$ 和 $\max(g_{v,i,0},g_{v,i,1})+\max(f_{u,j,0},f_{u,j,1}+a_{fa}-a_v)$ 取 $\max$，在统计了答案后再转移，就可以使每条路径不重复统计，因为是对儿子 $v_i$ 之前的所有满足 $j<i$ 的 $v_j$ 做统计。但是如果直接枚举 $i, j$ 的话，是有 $\mathcal{O}(v^2)$ 的复杂度的，在递推时做一个前缀 $\max$ 即可。

###### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#include<bits/stdc++.h>
using namespace std;
static char buf[50000],*paa=buf,*pd=buf;
static char buf2[50000],*pp=buf2;
#define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,50000,stdin),paa==pd)?EOF:*paa++
inline void pc(const char &ch){
	if(pp-buf2==50000) fwrite(buf2,1,50000,stdout),pp=buf2;
	*pp++=ch;
}
inline void pcc(){
	fwrite(buf2,1,pp-buf2,stdout);
	pp=buf2;
}
inline int read(){
	int w=1;
	register int x=0;register char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9')x=(x<<1)+(x<<3)+(c^48),c=getchar();
	return w*x;
}
inline void write(ll x){
	if(x<0) pc('-'),x=-x;
	static int sta[20];register int top=0;
	do{sta[top++]=x%10,x/=10;}while(x);
	while(top) pc(sta[--top]+48);
}
inline void we(register ll x){
	write(x);
	pc('\n');
}
void gmx(ll &x,ll y){if(x<y)x=y;}
const int N=1e5+10;const ll inf=0x3f3f3f3f3f3f3f3f;
int n,V;ll ans;
int a[N];
ll ss[N],f[N][110][2],g[N][110][2];
int head[N],cnt_e;
struct edge{ int v,nxt; } e[N<<1];
void adde(int u,int v){
	e[++cnt_e]=(edge){v,head[u]};
	head[u]=cnt_e;
}
int rt;
void dfs(int u,int fath){
	for(int i=head[u],v;i;i=e[i].nxt)if((v=e[i].v)!=fath)dfs(v,u);
	f[u][0][0]=g[u][0][0]=0;f[u][0][1]=g[u][0][1]=-inf;
	g[u][1][1]=ss[u];f[u][1][1]=ss[u]-a[fath];
	for(int i=head[u],v;i;i=e[i].nxt)if((v=e[i].v)!=fath){
		ll mx1=0,mx2=0;
		for(int j=0;j<=V;j++){
			gmx(mx1,g[u][j][0]),gmx(mx1,g[u][j][1]);
			gmx(mx2,f[u][j][0]),gmx(mx2,f[u][j][1]+a[fath]-a[v]);
			gmx(ans,max(f[v][V-j][0],f[v][V-j][1])+mx1);
			gmx(ans,max(g[v][V-j][0],g[v][V-j][1])+mx2);
		}
		for(int j=1;j<=V;j++)gmx(f[u][j][0],max(f[v][j][0],f[v][j][1])),gmx(f[u][j][1],max(f[v][j-1][0],f[v][j-1][1])+ss[u]-a[fath]);
		for(int j=1;j<=V;j++)gmx(g[u][j][0],max(g[v][j][0],g[v][j][1])),gmx(g[u][j][1],max(g[v][j-1][0],g[v][j-1][1])+ss[u]-a[v]);
	}
}
int main(){
	n=read(),V=read();
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=1,u,v;i<n;i++)u=read(),v=read(),adde(u,v),adde(v,u),ss[u]+=a[v],ss[v]+=a[u];
	dfs(1,0);
	we(ans);pcc();
	return 0;
}
```

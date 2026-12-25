补题。上下界网络流做法。把 $A_{i,j}$ 看做从节点 $i$ 向节点 $j$ 的流量。

显然的，连 $i\rightarrow j,j>i$ 的边，上界为 $B_{i,j}$，下界为 $0$。

令 $A$ 的每一行之和为 ${S_A}_i$，$B$ 的每一行之和为 ${S_B}_i$，则有
$$
{S_A}_i=\sum_{j=1}^nA_{i,j}=\frac{B_{i,i}}{2}+\sum_{j<i}B_{i,j}+(\sum_{j>i}A_{i,j}-\sum_{i<j}A_{j,i})
$$
然后为了方便，记 
$$
F_i=\sum_{j>i}A_{i,j}-\sum_{i<j}A_{j,i}\ \ \ \ C_i=\frac{B_{i,i}}{2}+\sum_{j<i}B_{i,j}
$$
所以
$$
{S_A}_i=F_i+C_i
$$
又因为
$$
\left\lfloor\frac{{S_B}_i}{2}\right\rfloor\le {S_A}_i\le\left\lceil\frac{{S_B}_i}{2}\right\rceil
$$
所以
$$
\left\lfloor\frac{{S_B}_i}{2}\right\rfloor-C_i\le F_i\le\left\lceil\frac{{S_B}_i}{2}\right\rceil-C_i
$$
再记
$$
L_i=\left\lfloor\frac{{S_B}_i}{2}\right\rfloor-C_i\ \ \ \ U_i=\left\lceil\frac{{S_B}_i}{2}\right\rceil-C_i
$$
所以
$$
L_i\le F_i\le U_i
$$
我们建一个虚点 $0$，如果连从 $0\rightarrow i$ 的边，表示需要向节点 $i$ 补流，否则需要从节点 $i$ 抽流。

发现 $U_i-L_i\le1$，可以开始分讨。

如果 $L_i\geq0$，则连 $i\rightarrow0$ 的边，上界为 $U_i$，下界为 $L_i$。

如果 $U_i\le0$，则连 $0\rightarrow i$ 的边，上界为 $-L_i$，下界为 $-U_i$。

如果 $L_i\le0\le U_i$，则只可能是 $L_i=-1,U_i=0$ 或者 $L_i=0,U_i=1$。

如果 $L_i=-1,U_i=0$，则连 $0\rightarrow i$ 的边，上界为 $1$，下界为 $0$。

如果 $L_i=0,U_i=1$，则连 $i\rightarrow0$ 的边，上界为 $1$，下界为 $0$。

这样就能满足行之和的约束了。容易发现 $B$ 是对称的，所以行之和满足，列之和也一定满足。

最后就是超源、超汇，像无源汇上下界网络流一样连即可（注意，要连虚点 $0$）。

然后跑一个可行流，如果满流，则说明有解。

那么怎么求 $A_{i,j}$ 呢，根据开头对 $A_{i,j}$ 的定义，即每条边的流量，然后用 $B_{i,j}-A_{i,j}$ 求 $A_{j,i}$ 即可。

时间复杂度是 $O(V^2E)$ 的，$E$ 是 $O(n^2)$ 的，所以时间复杂度可以看做 $O(n^4)$ 的，但实际效率相当于 $O(E\sqrt V)$，当然要卡卡常。

几个卡常小技巧：
1. 快读快输。
2. 循环展开。
3. 选择性开 ``long long``。

:::success[Code]
```
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int maxn=2200+10;
const int maxm=5e6+10;
const long long inf=1e18;
inline void write_(long long x){
	if(!x)return;
	write_(x/10);
	putchar(x%10+'0');
}
inline void write(long long x){
	if(!x)putchar('0');
	else{
		if(x<0) putchar('-'),x=-x;
		write_(x);
	}
}
inline int read(){
	int x=0,y=0;char c;
	while(!isdigit(c))y|=c=='-',c=getchar();
	while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return y?-x:x;
}
int n,m,s,t;
long long f[maxn];
struct node{
	int to,next,type;
	long long w;
}e[2*maxm];
int head[maxn],tot=1;
inline void add(int u,int v,long long w,int type){
	e[++tot].to=v;
	e[tot].w=w; e[tot].type=type;
	e[tot].next=head[u];
	head[u]=tot;
}
int dep[maxn],cur[maxn];
inline bool bfs(){
	queue<int> q;
	memset(dep,-1,sizeof(dep));
	q.push(s); dep[s]=0;
	while(!q.empty()){
		int u=q.front(); q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].to;
			if(dep[v]==-1&&e[i].w){
				dep[v]=dep[u]+1;
				q.push(v);
			}
		}
	}
	return dep[t]!=-1;
}
inline long long dfs(int u,long long flow){
	if(u==t) return flow;
	long long used=flow;
	for(int i=cur[u];i;i=e[i].next){
		cur[u]=i;
		int v=e[i].to;
		if(dep[v]==dep[u]+1&&e[i].w){
			long long rlow=dfs(v,min((long long)used,e[i].w));
			e[i].w-=rlow; e[i^1].w+=rlow;
			used-=rlow;
			if(used==0) break;
		}
	}
	return flow-used;
}
inline long long dinic(){
	long long ans=0;
	while(bfs()){
		memcpy(cur,head,sizeof(head));
		ans+=dfs(s,inf);
	}
	return ans;
}
int b[maxn][maxn],a[maxn][maxn];
long long S[maxn],C[maxn],L[maxn],U[maxn];
struct Edge{
	int u,v;
	long long l,r;
	int id;
}E[maxm];
int cnt;
inline void init(){
	cnt=0; tot=1;
	for(int i=0;i<=n+2;i++) head[i]=f[i]=S[i]=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++) b[i][j]=a[i][j]=0;
	} 
}
inline void solve(){
	long long sum=0;
	n=read(); s=n+1,t=n+2;
	init();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			b[i][j]=read();
			S[i]+=b[i][j];
		}
	}
	for(int i=1;i<=n;i++){
		if(b[i][i]&1){
			putchar('N'),putchar('o'),putchar('\n'); return;
		}
		for(int j=1;j<=n;j++){
			if(b[i][j]!=b[j][i]){
				putchar('N'),putchar('o'),putchar('\n'); return;
			}
		}
	}
	for(int i=1;i<=n;i+=2){
		C[i]=b[i][i]/2;
		for(int j=i+1;j<=n;j+=5){
			C[i]+=b[i][j]; C[i]+=b[i][j+1]; C[i]+=b[i][j+2]; C[i]+=b[i][j+3]; C[i]+=b[i][j+4];
		}
		L[i]=S[i]/2-C[i];
		U[i]=(S[i]+1)/2-C[i];
		C[i+1]=b[i+1][i+1]/2;
		for(int j=i+2;j<=n;j+=5){
			C[i+1]+=b[i+1][j]; C[i+1]+=b[i+1][j+1]; C[i+1]+=b[i+1][j+2]; C[i+1]+=b[i+1][j+3]; C[i+1]+=b[i+1][j+4];
		}
		L[i+1]=S[i+1]/2-C[i+1];
		U[i+1]=(S[i+1]+1)/2-C[i+1];
	}
	for(int u=1;u<=n;u++){
		for(int v=u+1;v<=n;v++){
			long long l=0,r=b[u][v];
			f[u]-=l; f[v]+=l;
			int id=tot+1;
			add(u,v,r-l,0); add(v,u,0,1);
			E[++cnt]={u,v,l,r,id};
		}
	}
	for(int i=1;i<=n;i++){
		if(!L[i]&&!U[i]) continue;
		int u,v;
		long long l,r;
		if(L[i]>=0) u=i,v=0,l=L[i],r=U[i];
		else if(U[i]<=0) u=0,v=i,l=-U[i],r=-L[i];
		else{
			if(L[i]==-1&&U[i]==0) u=0,v=i,l=0,r=1;
			else if(L[i]==0&&U[i]==1) u=i,v=0,l=0,r=1;
		}
		f[u]-=l; f[v]+=l;
		add(u,v,r-l,0); add(v,u,0,1);
	}
	for(int i=0;i<=n;i++){
		if(f[i]<0) add(i,t,-f[i],2),add(t,i,0,1);
		else if(f[i]>0){
			add(s,i,f[i],2),add(i,s,0,1);
			sum+=f[i];
		}
	}
	long long flow=dinic();
	if(flow!=sum){
		putchar('N'),putchar('o'),putchar('\n'); return;
	}
	putchar('Y'),putchar('e'),putchar('s'),putchar('\n');
	for(int i=1;i<=n;i++) a[i][i]=b[i][i]/2;
	for(int i=1;i<=cnt;i++){
		int u=E[i].u,v=E[i].v,id=E[i].id;
		long long r=E[i].r,w=e[id].w;
		long long flow=r-w;
		a[u][v]=flow; a[v][u]=b[u][v]-flow;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++) write(a[i][j]),putchar(' ');
		putchar('\n');
	}
}
int main(){
	int T;
	T=read();
	while(T--){
		init(); solve();
	}
	return 0;
}
```
:::

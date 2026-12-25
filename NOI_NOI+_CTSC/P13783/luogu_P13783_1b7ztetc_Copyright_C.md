模拟赛子母题。只不过那道题还要求了答案的字典序最小，而这道题只需要给出一组构造，其实稍微简单一些。

考虑从 $m=n-1$ 的情况入手，此时不需要考虑最小生成树的限制，那么判定是否有解是经典的贪心：枚举 $i=1,2,\dots,m$，给剩下的边中满足 $l_j\le i$ 且 $r_j$ 最小的填上 $i$ 即可。此时如果最小的 $r_j$ 已经 $<i$，或是没有满足条件的边，则一定无解。不难发现用优先队列轻松维护。

然后推广到一般情况。考虑给前 $n-1$ 条边建树，那么剩下的非树边相当于给出了若干条限制，即一条路径上边权的最大值必须**小于**这条非树边的权值。不妨设 $l_i,r_i$ 表示一条树边的权值区间，$l_j,r_j$ 表示一条非树边的权值区间，且现在 $i$ 这条树边在 $j$ 这条非树边所限制的路径上。所以有 $w_i<w_j$，所以对于这条限制的刻画方式，不难得到 $l_j=\max(l_j,l_i)$ 且 $r_i=\min(r_i,r_j)$。

所以，把 $l_i$ 和 $r_i$ 看作树边的两种边权，现在要实现的就是两个操作：找到一条路径上 $l_i$ 的最大值，以及将一条路径上所有的 $r_i$ 对一个定值取 $\min$。

直接树剖维护。第一个操作，使用 ST 表是平凡解决的；第二个操作用**反向 ST 表**的 trick 也可以解决。$n,m$ 同阶，复杂度就是干净的 $O(n\log n)$。

::::info[什么是反向 ST 表]
正常的 ST 表是 $O(n\log n)$ 预处理，$O(1)$ 查询区间最值。考虑把它反过来，实现一个 $O(1)$ 区间取最值、$O(n\log n)$ 最终处理的效果。

具体实现可以看代码。其实就是简单地反过来。
::::

::::success[码]
```cpp
#include<bits/stdc++.h>
#define fw fwrite(obuf,p3-obuf,1,stdout)
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define putchar(x) (p3-obuf<1<<20?(*p3++=(x)):(fw,p3=obuf,*p3++=(x)))
#define YES() (putchar('Y'),putchar('E'),putchar('S'),putchar('\n'))
#define NO() (putchar('N'),putchar('O'),putchar('\n'))
#define il inline
using namespace std;

char buf[1<<20],obuf[1<<20],*p1=buf,*p2=buf,*p3=obuf,str[20<<2];
il int read(){
	int x=0;
	char ch=getchar();
	while(!isdigit(ch))ch=getchar();
	while(isdigit(ch))x=x*10+(ch^48),ch=getchar();
	return x;
}
template<typename T>
il void write(T x,char sf='\n'){
	if(x<0)putchar('-'),x=~x+1;
	int top=0;
	do str[top++]=x%10,x/=10;while(x);
	while(top)putchar(str[--top]+48);
	if(sf^'#')putchar(sf);
}
using pii=pair<int,int>;
constexpr int MAXN=5e5+5;
int T,n,m,head[MAXN],tot;
int u[MAXN],v[MAXN];
int a[MAXN],b[MAXN],l[MAXN],r[MAXN];
int fa[MAXN],dep[MAXN],siz[MAXN],son[MAXN],top[MAXN],dfn[MAXN],rnk[MAXN],dfncnt;
struct{
	int v,to;
}e[MAXN<<1];
il void addedge(int u,int v){
	e[++tot]={v,head[u]};
	head[u]=tot;
}
namespace S1{
	int f[19][MAXN];
	il void init(){
		for(int i=1;i<=n;i++) f[0][i]=a[rnk[i]];
		for(int j=1;j<=__lg(n);j++)
			for(int i=1;i+(1<<j)-1<=n;i++)
				f[j][i]=max(f[j-1][i],f[j-1][i+(1<<(j-1))]);
	}
	il int amx(int l,int r){
		int s=__lg(r-l+1);
		return max(f[s][l],f[s][r-(1<<s)+1]);
	}
}
namespace S2{ // 反向 ST 表
	int f[19][MAXN];
	il void init(){
		for(int i=0;i<=__lg(n);i++) memset(f[i],0x3f,(n+1)<<2);
	}
	il void mdf(int l,int r,int k){
		int s=__lg(r-l+1);
		f[s][l]=min(f[s][l],k);
		f[s][r-(1<<s)+1]=min(f[s][r-(1<<s)+1],k);
	}
	il void fnl(){
		for(int j=__lg(n);j;j--)
			for(int i=1;i+(1<<j)-1<=n;i++){
				f[j-1][i]=min(f[j-1][i],f[j][i]);
				f[j-1][i+(1<<(j-1))]=min(f[j-1][i+(1<<(j-1))],f[j][i]);
			}
		for(int i=1;i<=n;i++) b[rnk[i]]=min(b[rnk[i]],f[0][i]);
	}
}
il void dfs(int u,int fno){
	dep[u]=dep[fa[u]=fno]+1;
	siz[u]=1;
	for(int i=head[u],v;i;i=e[i].to){
		if((v=e[i].v)==fno) continue;
		dfs(v,u);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v;
	}
}
il void dfs2(int u,int t){
	top[u]=t;
	dfn[u]=++dfncnt;
	rnk[dfn[u]]=u;
	if(!son[u]) return;
	dfs2(son[u],t);
	for(int i=head[u],v;i;i=e[i].to)
		if(!top[v=e[i].v]&&v!=son[u])
			dfs2(v,v);
}
il void mdf(int x,int y,int k){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		S2::mdf(dfn[top[x]],dfn[x],k);
		x=fa[top[x]];
	}
	if(dfn[x]==dfn[y]) return;
	if(dfn[x]>dfn[y]) swap(x,y);
	S2::mdf(dfn[x]+1,dfn[y],k);
}
il int amx(int x,int y){
	int res=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res=max(res,S1::amx(dfn[top[x]],dfn[x]));
		x=fa[top[x]];
	}
	if(dfn[x]==dfn[y]) return res;
	if(dfn[x]>dfn[y]) swap(x,y);
	res=max(res,S1::amx(dfn[x]+1,dfn[y]));
	return res;
}
vector<pii>vec[MAXN];
int ans[MAXN];
il void chk(){
	for(int i=1;i<=m;i++) vec[l[i]].emplace_back(r[i],i);
	priority_queue<pii,vector<pii>,greater<pii>>q;
	for(int i=1;i<=m;i++){
		for(auto x:vec[i]) q.push(x);
		if(q.empty()||q.top().first<i) return NO(),void();
		ans[q.top().second]=i;
		q.pop();
	}
	YES();
	for(int i=1;i<=m;i++) write(ans[i]," \n"[i==m]);
}
il void sve(){
	n=read(),m=read();
	for(int i=1;i<=m;i++){
		u[i]=read(),v[i]=read(),l[i]=read(),r[i]=read();
		if(i<n) addedge(u[i],v[i]),addedge(v[i],u[i]);
	}
	dfs(1,0),dfs2(1,1);
	for(int i=1;i<n;i++){
		a[dep[u[i]]<dep[v[i]]?v[i]:u[i]]=l[i];
		b[dep[u[i]]<dep[v[i]]?v[i]:u[i]]=r[i];
	}
	S1::init(),S2::init();
	for(int i=n;i<=m;i++){
		mdf(u[i],v[i],r[i]);
		l[i]=max(l[i],amx(u[i],v[i]));
	}
	S2::fnl();
	for(int i=1;i<n;i++) r[i]=b[dep[u[i]]<dep[v[i]]?v[i]:u[i]];
	chk();
}
il void cls(){
	memset(head,0,(n+1)<<2);
	memset(son,0,(n+1)<<2);
	memset(top,0,(n+1)<<2);
	tot=dfncnt=0;
	for(int i=1;i<=m;i++) vec[i].clear();
}

int main(){
	T=read();
	while(T--) sve(),cls();
	return fw,0;
}
```
::::

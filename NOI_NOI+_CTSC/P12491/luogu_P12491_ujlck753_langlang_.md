处理静态树上路径问题可以考虑点分治。

选出一个中心 g 后，设他这个子树有 $k$ 个节点（不包括 g），分别为 $u_i$ 设其到 g 的路径上的 $a$ 的最小值为 $A_i$，$b$ 的和（不包括 g）为 $B_i$ 显然一条路径是合法的只有当两个端点（设为 $u_x$ 和 $u_y$），满足 $\min(A_x,A_y)\times (B_x+B_y+b_g)\ge V$ 且他们不再删去 g 后的同一个联通块内。然后我们按照 $A$ 的顺序从大到小统计，这样只要找到第一个满足 $B_j\ge\left \lceil \frac{V}{A_i}\right\rceil-B_i-b_g$ 且不和 $i$ 在一组的即可，对于前一条式子应该很好处理，重点是后面那个条件，可以考虑维护出区间最小值及其颜色，以及与最小值不同色的次小值及其颜色，可以通过现离散化再跑线段树或树状数组来写。

鉴于代码比较难写，可以参考一下我的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int f=1,n=0;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')n=n*10+c-'0',c=getchar();
	return n*f;
}
void chkmax(int &a,int b){a=max(a,b);}
void chkmin(int &a,int b){a=min(a,b);}
const int N=2e5+5,M=2*N;
const int inf=2e18;
int n,k,a[N],b[N],ans=inf;
int h[N],e[M],ne[M],idx;
int vis[N],g,mmin,siz[N];
struct Node{
	int A,B,C;
};
int x[N];int m;
bool cmp(Node x,Node y){return x.A>y.A;}
Node q[N];int rt=0;
set<pair<int,int> > st;
void add(int a,int b){e[++idx]=b,ne[idx]=h[a],h[a]=idx;}
void dfs1(int u,int dad){
	siz[u]=1;
	for(int i=h[u];i;i=ne[i]){
		int v=e[i];if(v==dad||vis[v])continue;
		dfs1(v,u);siz[u]+=siz[v];
	}
}
void dfs2(int u,int dad,int root){
	int now=siz[root]-siz[u];
	for(int i=h[u];i;i=ne[i]){
		int v=e[i];if(v==dad||vis[v])continue;
		dfs2(v,u,root);chkmax(now,siz[v]);
	}
	if(now<mmin)mmin=now,g=u;
}
void dfs3(int u,int dad,int mina,int sumb,int root){
	q[++rt]={mina,sumb,root};
	for(int i=h[u];i;i=ne[i]){
		int v=e[i];if(v==dad||vis[v])continue;
		dfs3(v,u,min(mina,a[v]),sumb+b[v],root);
	}
}
struct BIT{
	int c1=0,c2=0,m1=inf,m2=inf;
}c[N];
void push(BIT &x,int y,int c){
	if(!c)return ;
	if(c==x.c1)chkmin(x.m1,y);
	else if(c==x.c2){
		if(y<x.m1){
			x.m2 = x.m1; x.c2 = x.c1;
			x.m1 = y;    x.c1 = c;
		}
		else chkmin(x.m2,y);
	}
	else{
		if(y<x.m1)x.m2=x.m1,x.c2=x.c1,x.m1=y,x.c1=c;
		else if(y<x.m2)x.m2=y,x.c2=c;
	}
}
void update(int x,int val,int col){
	for(int i=x;i;i-=i&-i){
		push(c[i],val,col);
	}
}
BIT ask(int x){
	BIT ans;
	for(int i=x;i<N;i+=i&-i){
		push(ans,c[i].m1,c[i].c1);
		push(ans,c[i].m2,c[i].c2);
	}return ans;
}
void solve(int u){
	dfs1(u,0);g=0,mmin=inf;
	dfs2(u,0,u);
	rt=0;vis[g]=1;
	for(int i=h[g];i;i=ne[i]){
		int v=e[i];if(vis[v])continue;
		dfs3(v,g,min(a[g],a[v]),b[v],v);
	}
	sort(q+1,q+rt+1,cmp);
	if(a[g]*b[g]>=k)chkmin(ans,b[g]);
	m=0;
	for(int i=1;i<=rt;++i){
		if((q[i].B+b[g])*q[i].A>=k)chkmin(ans,q[i].B+b[g]);
		x[++m]=q[i].B;
	}
	sort(x+1,x+m+1);m=unique(x+1,x+m+1)-(x+1);
	for(int i=1;i<=rt;++i){
		int Min=(k+q[i].A-1)/q[i].A-b[g]-q[i].B;
		BIT F=ask(lower_bound(x+1,x+m+1,Min)-x);
		if(F.c1!=q[i].C)chkmin(ans,F.m1+b[g]+q[i].B);
		else if(F.c2)chkmin(ans,F.m2+b[g]+q[i].B);
		update(lower_bound(x+1,x+m+1,q[i].B)-x,q[i].B,q[i].C);
	}
	for (int i=1;i<=rt;++i){
	    int p=lower_bound(x+1,x+m+1,q[i].B)-x;
	    for (;p;p-=p&-p)c[p].c1=c[p].c2=0,c[p].m1=c[p].m2=inf;
	}
	for(int i=h[g];i;i=ne[i]){
		int v=e[i];if(vis[v])continue;
		solve(v);
	}
}
signed main(){
	n=read(),k=read();
	for(int i=1;i<=n;++i)a[i]=read(),b[i]=read();
	for(int i=1;i<n;++i){
		int u=read(),v=read();
		add(u,v),add(v,u);
	}
	solve(1);
	printf("%lld\n",ans);
	return 0;
}
```

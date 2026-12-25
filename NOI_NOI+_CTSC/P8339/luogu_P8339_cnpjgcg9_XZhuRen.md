**虚树**和**二维数点**板子。

每个钥匙不超过 $5$ 个是个
好性质。

考虑可以对每种颜色统计答案，有用的点个数不超过 $5n$，考虑虚树，有用点不超过 $10n$。

但是颜色数没有上限，且一次询问不止一个答案，没办法像 [P5526](https://www.luogu.com.cn/problem/P5526) 一样，直接枚举颜色统计。

贡献独立，考虑一次贡献对哪些询问有用，容易发现：虚树上钥匙和点在一条路径上呈括号式配对，所以每个钥匙开始在虚树上 DFS，然后遇到匹配的宝箱就有一个贡献了。

由于这限定了 $u,v$ 各自范围在哪里，所以考虑二维数点，树状数组扫一遍。

代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
#define mkp make_pair
template<typename T>
void in(T &n){
	n=0;char c=getchar();bool flag=0;
	for(;c<'0'||c>'9';c=getchar()) if (c=='-') flag=1;
	for(;c>='0'&&c<='9';c=getchar()) (n*=10)+=(c^48);
	if (flag) n=-n;
}
const int N=5e6+5;
struct Gra{
	struct edge{
		int u,v,nxt;
	}g[N*2];
	int head[N]={0},tote=0;
	void ae(int u,int v){
		g[++tote]=(edge){u,v,head[u]};
		head[u]=tote;
	}
}g,gt;
int dfn[N],mxd[N],tdfn=0;
int d[N],fa[N];
int dfns[20][N];
int n,q;
void dfs(int u,int Fa,int dep){
	fa[u]=Fa;d[u]=dep;dfn[u]=++tdfn;
	dfns[0][tdfn]=u;
	for(int e=g.head[u],v;e;e=g.g[e].nxt){
		v=g.g[e].v;if(v==Fa)continue;
		dfs(v,u,dep+1);
	}
	mxd[u]=tdfn;
}
int tp[N];
int C[N];
int cmpr(int x,int y){return (d[x]==d[y]?dfn[x]>dfn[y]:d[x]<d[y])?x:y;}
vector<pair<int,int> >stt;
vector<int>cp[N];
struct Point{
	int x,y,id;
	bool operator <(const Point &o)const{return y<o.y;}
}ask[N];
struct Seg{
	int y,l,r,op;
	bool operator <(const Seg&o)const{
		return y<o.y;
	}
}sg[N];
int tots=0;
void init(){
	int u,v;
	in(n),in(q);
	for(int i=1;i<=n;i++){
		in(tp[i]),in(C[i]);
		cp[C[i]].push_back(i);
	}
	for(int i=1;i<n;i++){
		in(u),in(v);
		g.ae(u,v);
		g.ae(v,u);
	}
	dfs(1,0,0);
	for(int len=2,k=1;len<=n;k++,len<<=1)
	for(int i=1;i+len-1<=n;i++)
	dfns[k][i]=cmpr(dfns[k-1][i],dfns[k-1][i+len/2]);
	for(int i=1;i<=q;i++){
		in(u),in(v);
		ask[i].x=dfn[u],ask[i].y=dfn[v];
		ask[i].id=i;
	}
}
int Lca(int u,int v){
	if(u==v)return u;
	int l=dfn[u],r=dfn[v];
	if(l>r)swap(l,r);
	l++;int k=log2(r-l+1),len=1<<k;
	return fa[cmpr(dfns[k][l],dfns[k][r-len+1])];
}
int upto(int u,int v){
	if(u==v)return u;
	int l=dfn[u],r=dfn[v];
	if(l>r)swap(l,r);
	l++;int k=log2(r-l+1),len=1<<k;
	return cmpr(dfns[k][l],dfns[k][r-len+1]);//找dfn最靠近v的深度最小，相当于找u到v的下一个
}
int totv=0;
int pnt[N];
bool Cmp(int x,int y){return dfn[x]<dfn[y];}
void build_tree(){
	sort(pnt+1,pnt+1+totv,Cmp);
	int tv=totv;
	for(int i=2;i<=tv;i++)
		pnt[++totv]=Lca(pnt[i-1],pnt[i]);
	sort(pnt+1,pnt+1+totv,Cmp);
	totv=unique(pnt+1,pnt+1+totv)-pnt-1;
	gt.tote=0;
	for(int i=1;i<=totv;i++)gt.head[pnt[i]]=0;
	for(int i=2;i<=totv;i++)
		gt.ae(Lca(pnt[i-1],pnt[i]),pnt[i]),
		gt.ae(pnt[i],Lca(pnt[i-1],pnt[i]));
}
void Add(int u,int v){
	int lca=Lca(u,v);
	if(lca==u){//从上到下
		int tu=upto(u,v);
		sg[++tots]=(Seg){dfn[v],1,n,1};
		sg[++tots]=(Seg){mxd[v]+1,1,n,-1};
		sg[++tots]=(Seg){dfn[v],dfn[tu],mxd[tu],-1};
		sg[++tots]=(Seg){mxd[v]+1,dfn[tu],mxd[tu],1};
	}else if(lca==v){//从下到上
		int tv=upto(u,v);
		sg[++tots]=(Seg){1,dfn[u],mxd[u],1};
		sg[++tots]=(Seg){dfn[tv],dfn[u],mxd[u],-1};
		sg[++tots]=(Seg){mxd[tv]+1,dfn[u],mxd[u],1};
	}else{//各自子树
		sg[++tots]=(Seg){dfn[v],dfn[u],mxd[u],1};
		sg[++tots]=(Seg){mxd[v]+1,dfn[u],mxd[u],-1};
	}
}
void solve(int u,int Fa,int now,int c,int Stt){
	if(C[u]==c)now+=tp[u]==1?1:-1;
	if(now<0)return;
	if(now==0){Add(Stt,u);return;}
	for(int e=gt.head[u],v;e;e=gt.g[e].nxt){
		v=gt.g[e].v;if(v==Fa)continue;
		solve(v,u,now,c,Stt);
	}
}
int Ans[N];
int ys[N];
int toty=0;
#define lowbit(x) (x&-x)
int bit[N];
void Adt(int x,int y){for(;x<=n;x+=lowbit(x))bit[x]+=y;}
int Qry(int x){int res=0;for(;x>0;x-=lowbit(x))res+=bit[x];return res;}
void Add(int l,int r,int x){Adt(l,x),Adt(r+1,-x);}
void work(){
	for(int c=1;c<=n;c++){
		totv=0;
		for(auto u:cp[c])pnt[++totv]=u;
		build_tree();
		for(auto u:cp[c])if(tp[u]==1)solve(u,0,0,c,u);
	}
	sort(ask+1,ask+1+q);
	sort(sg+1,sg+1+tots);
	for(int i=1;i<=tots;i++)ys[++toty]=sg[i].y;
	for(int i=1;i<=q;i++)ys[++toty]=ask[i].y;
	sort(ys+1,ys+1+toty);
	toty=unique(ys+1,ys+1+toty)-ys-1;
	int ps=1,pa=1;
	for(int i=1;i<=toty;i++){
		int y=ys[i];
		while(ps<=tots&&sg[ps].y<=y){Add(sg[ps].l,sg[ps].r,sg[ps].op);ps++;}
		while(pa<=q&&ask[pa].y<=y){Ans[ask[pa].id]=Qry(ask[pa].x);pa++;}
	}
	for(int i=1;i<=q;i++)printf("%d\n",Ans[i]);
}
int main(){
	init();work();
	return 0;
}
```

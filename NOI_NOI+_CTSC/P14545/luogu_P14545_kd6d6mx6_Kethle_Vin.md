# 题意
$N$ 个点 $M$ 条边连通无向图，求出对于每个边，若最小生成树中可以包含第 $x$ 条边，求出这一条边的边权的最大可能值。
# 解题
考虑对于最小生成树的树边和非树边分类讨论，先跑一遍 Kruskal 把树边标记一下然后建出最小生成树，然后考虑答案。

- 对于一条非树边，只要他的边权不大于两端点间最小生成树上路径的最大值就有机会成为树边，因为这样就能取代最大的那条边，所以他的答案就是路径上边权的最大值。
- 对于连接 $u$ 和 $v$ 两个的树边，他必须能够取代所有能连接 $u$ 和 $v$ 所在的两个连通块的非树边，那么可以再上面处理非树边时将路径上的树边边权和该非树边取较小值，因为这样子可以更新每条可能被至少一条非树边影响的树边，注意这里的修改只用于计算树边的答案。
- 对于不可能被任何非树边影响的树边，答案是 $10^9$，因为初始值可以设为极大值所以不需要怎么特殊处理。

考虑维护，最简单的思路是树链剖分加上区间取较小值的线段树，因为不维护区间和所以不用吉司机线段树，普通线段树上懒标记即可，类似的技巧在[序列版](https://www.luogu.com.cn/problem/P8024)里出现过，是一样的所以在这里不过多赘述，然后注意到这一题树剖只维护了路径信息没有维护子树信息，所以考虑重链线段树，就是每条重链单开一条线段树，这样可以快好几倍，是个很实用的技巧。
# 代码
:::success[有点长的代码]
```cpp
#include<bits/stdc++.h>
#define re ree()
#define fir first
#define sec second
#define LL long long
#define ls(x) (t[x].lc)
#define rs(x) (t[x].rc)
#define pii pair<int,int>
#define pll pair<long long,long long>
#define debug(x) cout<<'\n'<<#x<<':'<<x<<'\n';
using namespace std;
static char ibuf[1<<22],*ip1=ibuf,*ip2=ibuf;
inline char mygc(){
	if(ip1==ip2){ip2=(ip1=ibuf)+fread(ibuf,1,1<<22,stdin);if(ip1==ip2)return 0;}
	return *ip1++;
}
static char obuf[1<<22];static int op=0;
inline void fl(){if(op){fwrite(obuf,1,op,stdout);op=0;}}
inline void oc(char c){if(op==(1<<22))fl();obuf[op++]=c;}
inline void write(long long x){
	static char o[64];int c=0;
	if(x<0){oc('-');x=-x;}
	do{o[c++]=x%10+'0';x/=10;}while(x);
	while(c)oc(o[--c]);
}
inline long long ree()																										{long long x=0,f=1;char c=0;while(c<'0'||c>'9'){if(c=='-')f=-1;c=mygc();}while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c-'0');c=mygc();}return x*f;}
const long long maxn=1e6+7,V=1e9+7,inf=1e18+7;
long long n,q,tot,head[maxn],son[maxn],fa[maxn],dep[maxn],siz[maxn],id[maxn],l[maxn],r[maxn],top[maxn],cnt,pre[maxn],val[maxn],rt;
long long E[maxn],root[maxn],tott,bo2[maxn];
namespace SEG{
	
long long a[maxn];
struct Segment{
	long long lc,rc,mix,tagx,tagn,dat;
}t[maxn<<1];
inline void update(int p){
	Segment &L=t[ls(p)],&R=t[rs(p)];
	long long x=L.mix,y=R.mix;
	t[p].mix=x<y?x:y;
	x=L.dat;y=R.dat;
	t[p].dat=x>y?x:y;
	return ;
}
inline void spread(int p){
	long long tx=t[p].tagx,tn=t[p].tagn;
	if(tx==-inf&&tn==inf)return;
	Segment &L=t[ls(p)],&R=t[rs(p)];
	if(tx!=-inf){
		L.mix=max(L.mix,tx);
		L.tagn=max(L.tagn,tx);
		L.tagx=max(L.tagx,tx);
		R.mix=max(R.mix,tx);
		R.tagn=max(R.tagn,tx);
		R.tagx=max(R.tagx,tx);
		t[p].tagx=-inf;
	}
	if(tn!=inf){
		L.mix=min(L.mix,tn);
		L.tagn=min(L.tagn,tn);
		L.tagx=min(L.tagx,tn);
		R.mix=min(R.mix,tn);
		R.tagn=min(R.tagn,tn);
		R.tagx=min(R.tagx,tn);
		t[p].tagn=inf;
	}
	return ;
}
inline void build(int p,int x,int y){
	t[p].tagn=inf;
	t[p].tagx=-inf;
	if(x==y){
		t[p].mix=inf;
		t[p].dat=a[x];
		return ;
	}
	t[p].lc=++tott;
	t[p].rc=++tott;
	int mid=(x+y)>>1;
	build(ls(p),x,mid);
	build(rs(p),mid+1,y);
	update(p);
	return ;
}
inline void tmax(int p,int L,int R,int l,int r,long long v){
	if(l<=L&&r>=R){
		t[p].dat=v;
		t[p].mix=v;
		return ;
	}
	spread(p);
	int mid=(L+R)>>1;
	if(l<=mid){
		tmax(ls(p),L,mid,l,r,v);
	}
	if(r>mid){
		tmax(rs(p),mid+1,R,l,r,v);
	}
	update(p);
	return ;
}
inline void tmin(int p,int L,int R,int l,int r,long long v){
	if(l<=L&&r>=R){
		t[p].mix=min(t[p].mix,v);
		t[p].tagn=min(t[p].tagn,v);
		t[p].tagx=min(t[p].tagx,v);
		return ;
	}
	spread(p);
	int mid=(L+R)>>1;
	if(l<=mid){
		tmin(ls(p),L,mid,l,r,v);
	}
	if(r>mid){
		tmin(rs(p),mid+1,R,l,r,v);
	}
	update(p);
	return ;
}
inline long long ask(int p,int L,int R,int l,int r){
	if(l<=L&&r>=R){
		return t[p].dat;
	}
	spread(p);
	int mid=(L+R)>>1;
	long long res=-inf,tmp;
	if(l<=mid){
		tmp=ask(ls(p),L,mid,l,r);
		if(tmp>res)res=tmp;
	}
	if(r>mid){
		tmp=ask(rs(p),mid+1,R,l,r);
		if(tmp>res)res=tmp;
	}
	return res;
}
inline long long askp(int p,int L,int R,int l,int r){
	if(l<=L&&r>=R){
		return t[p].mix;
	}
	spread(p);
	int mid=(L+R)>>1;
	long long res=inf,tmp;
	if(l<=mid){
		tmp=askp(ls(p),L,mid,l,r);
		if(tmp<res)res=tmp;
	}
	if(r>mid){
		tmp=askp(rs(p),mid+1,R,l,r);
		if(tmp<res)res=tmp;
	}
	return res;
}
	
}
using namespace SEG;
namespace HLD{
	
struct node{
	int nxt,to;
	long long w;
}e[maxn<<1];

inline void add(long long x,long long y,long long val){
    e[++tot].to=y;
    e[tot].nxt=head[x];
    e[tot].w=val;
    head[x]=tot;
    return ;
}

inline void dfs1(long long x,long long f,long long deep){
	fa[x]=f;
	siz[x]=1;
	dep[x]=deep;
	long long tmp=-1;
	for(int i=head[x];i;i=e[i].nxt){
		long long y=e[i].to;
		if(y==fa[x]){
			continue;
		}
		val[y]=e[i].w;
		dfs1(y,x,dep[x]+1);
		siz[x]+=siz[y];
		if(siz[y]>tmp){
			tmp=siz[y];
			son[x]=y;
		}
	}
	return ;
}

inline void dfs2(long long x,long long tp){
	id[x]=++cnt;
	r[x]=cnt;
	top[x]=tp;
	l[x]=id[x];
	E[tp]=cnt;
	if(x==rt){
		a[cnt]=-inf;
	}
	else{
		a[cnt]=val[x];
	}
	if(son[x]==0){
		return;
	}
	dfs2(son[x],tp);
	for(int i=head[x];i;i=e[i].nxt){
		long long y=e[i].to;
		if(y==fa[x]||y==son[x]){
			continue;
		}
		dfs2(y,y);
	}
	r[x]=cnt;
	return ;
}

inline long long qpath(int x,int y){
	long long res=-inf,tmp;
	while(top[x]!=top[y]){
		long long tx=top[x],ty=top[y];
		if(dep[tx]<dep[ty]){
			swap(x,y);
			long long ttt=tx;tx=ty;ty=ttt;
		}
		tmp=ask(root[tx],id[tx],E[tx],id[tx],id[x]);
		if(tmp>res)res=tmp;
		x=fa[tx];
	}
	long long ix=id[x],iy=id[y];
	if(ix>iy){
		long long ttt=ix;ix=iy;iy=ttt;
	}
	long long tt=top[x];
	tmp=ask(root[tt],id[tt],E[tt],ix+1,iy);
	if(tmp>res)res=tmp;
	return res;
}
inline long long vpath(int x,int y){
	long long res=inf,tmp;
	while(top[x]!=top[y]){
		long long tx=top[x],ty=top[y];
		if(dep[tx]<dep[ty]){
			swap(x,y);
			long long ttt=tx;tx=ty;ty=ttt;
		}
		tmp=askp(root[tx],id[tx],E[tx],id[tx],id[x]);
		if(tmp<res)res=tmp;
		x=fa[tx];
	}
	long long ix=id[x],iy=id[y];
	if(ix>iy){
		long long ttt=ix;ix=iy;iy=ttt;
	}
	long long tt=top[x];
	tmp=askp(root[tt],id[tt],E[tt],ix+1,iy);
	if(tmp<res)res=tmp;
	return res;
}

inline void apath(int x,int y,long long del){
	while(top[x]!=top[y]){
		long long tx=top[x],ty=top[y];
		if(dep[tx]<dep[ty]){
			swap(x,y);
			long long ttt=tx;tx=ty;ty=ttt;
		}
		tmin(root[tx],id[tx],E[tx],id[tx],id[x],del);
		x=fa[tx];
	}
	long long ix=id[x],iy=id[y];
	if(ix>iy){
		long long ttt=ix;ix=iy;iy=ttt;
	}
	long long tt=top[x];
	tmin(root[tt],id[tt],E[tt],ix+1,iy,del);
	return ;
}

inline void ppath(int x,int y,long long del){
	while(top[x]!=top[y]){
		long long tx=top[x],ty=top[y];
		if(dep[tx]<dep[ty]){
			swap(x,y);
			long long ttt=tx;tx=ty;ty=ttt;
		}
		tmax(root[tx],id[tx],E[tx],id[tx],id[x],del);
		x=fa[tx];
	}
	long long ix=id[x],iy=id[y];
	if(ix>iy){
		long long ttt=ix;ix=iy;iy=ttt;
	}
	long long tt=top[x];
	tmax(root[tt],id[tt],E[tt],ix+1,iy,del);
	return ;
}

	
}
using namespace HLD;
long long m,ff[maxn],bo[maxn];
inline int getf(int x){
	if(x==ff[x]){
		return x;
	}
	ff[x]=getf(ff[x]);
	return ff[x];
}
inline void merged(int x,int y){
	int fx=getf(x),fy=getf(y);
	ff[fx]=fy;
	return ;
}
void rst(){
	for(int i=1;i<=n;i++){
		ff[i]=i;
	}
	return ;
}
struct E2{
	long long u,v,w,id;
}p[maxn];
bool cmp(const E2 &a,const E2 &b){
	return a.w<b.w;
}
long long tote,ans[maxn];
int main(){
	//freopen("P14545_15.in","r",stdin);
    //freopen("coin.out","w",stdout);
	n=re;
	m=re;
	rst();
	for(int i=1;i<=m;i++){
		p[i].u=re;
		p[i].v=re;
		p[i].w=re;
		p[i].id=i;
	}
	sort(p+1,p+m+1,cmp);
	for(int i=1;i<=m;i++){
		if(getf(p[i].u)!=getf(p[i].v)){
			bo[i]=1;
			merged(p[i].u,p[i].v);
			add(p[i].u,p[i].v,p[i].w);
			add(p[i].v,p[i].u,p[i].w);
		}
	}
	rt=1;
	dfs1(rt,0,1);
	dfs2(rt,rt);
	for(int i=1;i<=n;i++){
		if(!bo2[top[i]]){
			root[top[i]]=++tott;
			build(tott,id[top[i]],E[top[i]]);
			bo2[top[i]]=1;
		}
	}
	for(int i=1;i<=m;i++){
		if(!bo[i]){
			long long u=p[i].u,v=p[i].v;
			ans[p[i].id]=min(1000000000LL,qpath(u,v));
			apath(u,v,p[i].w);
		}
	}
	for(int i=1;i<=m;i++){
		if(bo[i]){
			ans[p[i].id]=min(1000000000LL,vpath(p[i].u,p[i].v));
		}
	}
	for(int i=1;i<=m;i++){
		write(ans[i]);
		oc('\n');
	}
	fl();
    return 0;
}
```

:::

[Colorful Tree](https://www.luogu.com.cn/problem/P9665)

给定一棵树，起始时只有一号节点有颜色，每次进行两种操作中的一种：

- 给一个没有颜色的节点加上颜色
- 修改一个节点的颜色

每次操作后，输出异色点的直径。

首先维护同色点的直径是平凡的，对于两个点集 $S$ 和 $T$，其直径端点分别为 $(x,y)$ 和 $(u,v)$，合并两个点集后新的直径的两端点一定出自这四个节点中的两个，共 $\dbinom{4}{2}=6$ 种情况，可以 $\mathcal{O}(1)$ 判断。

对于每个颜色开一个以点编号为下标的线段树，在每一层合并左右儿子的直径，这样在每次修改之后我们都可以得到当前的同色直径。

再开一个以颜色为下标的线段树，叶子节点储存每个颜色的同色直径（包括其对应的端点），然后将这些直径依次向上合并，统计合并的过程中**异色**点对的距离最大值，同样将这些最大值向上合并，根节点的最大值即是答案。

若使用 ST 表 $\mathcal{O}(n\log n)-\mathcal{O}(1)$ 地求 $\mathrm{lca}$，则时间复杂度 $\mathcal{O}(n\log n)$。

由于 CF 的机子比较卡常，所以下面的代码写的比较丑陋。

Code:

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define mp make_pair
#define pb push_back
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=500010,M=3000010,INF=0x3f3f3f3f;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline void swap(int &x,int &y){x^=y^=x^=y;}
int head[N],ver[N<<1],edge[N<<1],Next[N<<1],tot;
ll d[N],in[N],st[N<<1][20],lg[N<<1],ts;
int T,n,m,cnt,col[N],rt[N];
struct rec{
	int op,x,c,z;
}q[N];
void add(int x,int y,int z){
	ver[++tot]=y,edge[tot]=z,Next[tot]=head[x],head[x]=tot;
}
void dfs(int x,int fa){
    in[x]=++ts;st[ts][0]=x;
    for(int i=head[x];i;i=Next[i]){
        int y=ver[i],z=edge[i];
        if(y==fa)continue;
        d[y]=d[x]+z;
        dfs(y,x);
    }
    ++ts;
    if(fa)st[ts][0]=fa;
}
void init(){
    for(int j=1;(1<<j)<=ts;j++)
        for(int i=1;i+(1<<j)-1<=ts;i++){
            int x=st[i][j-1],y=st[i+(1<<(j-1))][j-1];
            st[i][j]=(d[x]<d[y])?x:y;
        }
}
int lca(int x,int y){
    int l=in[x],r=in[y];
    if(l>r)swap(l,r);int ln=lg[r-l+1];
    return d[st[l][ln]]<d[st[r-(1<<ln)+1][ln]]?st[l][ln]:st[r-(1<<ln)+1][ln];
}
ll dist(int x,int y){
    return d[x]+d[y]-2*d[lca(x,y)];
}
struct SegmentTree{
	int l,r;
	ll dat;
	pair<int,int> h;
	#define l(x) tree[x].l
	#define r(x) tree[x].r
	#define h(x) tree[x].h
	#define dat(x) tree[x].dat
}tree[M<<2];
pair<int,int> merge(ll &dis,pair<int,int> u,pair<int,int> v){
	if(!u.fi){
		if(col[v.fi]!=col[v.se])
			dis=dist(v.fi,v.se);
		return v;
	}
	if(!v.fi){
		if(col[u.fi]!=col[u.se])
			dis=dist(u.fi,u.se);
		return u;
	}
	int l1=u.fi,r1=u.se;
	int l2=v.fi,r2=v.se;
	ll len=0;
	pair<int,int> res;
	ll d1=dist(l1,r1),d2=dist(l2,r2);
	ll d3=dist(l1,l2),d4=dist(r1,r2);
	ll d5=dist(l1,r2),d6=dist(r1,l2);
	if(d1>=len)len=d1,res=mp(l1,r1);
	if(d2>=len)len=d2,res=mp(l2,r2);
	if(d3>=len)len=d3,res=mp(l1,l2);
	if(d4>=len)len=d4,res=mp(r1,r2);
	if(d5>=len)len=d5,res=mp(l1,r2);
	if(d6>=len)len=d6,res=mp(r1,l2);
	if(d1>=dis&&col[l1]!=col[r1])dis=d1;
	if(d2>=dis&&col[l2]!=col[r2])dis=d2;
	if(d3>=dis)dis=d3;
	if(d4>=dis)dis=d4;
	if(d5>=dis)dis=d5;
	if(d6>=dis)dis=d6;
	return res;
}
int build(){
	int p=++cnt;
	l(p)=r(p)=dat(p)=0;
	h(p)=mp(0,0);
	return p;
}
void insert(int p,int l,int r,int pos,pair<int,int> t){
	if(l==r){h(p)=t;return;}
	int mid=(l+r)>>1;ll dis=0;
	if(pos<=mid){
		if(!l(p))l(p)=build();
		insert(l(p),l,mid,pos,t);
	}
	else{
		if(!r(p))r(p)=build();
		insert(r(p),mid+1,r,pos,t);
	}
	if(!l(p))h(p)=h(r(p));
	if(!r(p))h(p)=h(l(p));
	if(l(p)&&r(p))h(p)=merge(dis,h(l(p)),h(r(p)));
}
void change(int p,int l,int r,int pos,pair<int,int> t){
	if(l==r){h(p)=t;return;}
	int mid=(l+r)>>1;ll dis=0;
	if(pos<=mid){
		if(!l(p))l(p)=build();
		change(l(p),l,mid,pos,t);
	}
	else{
		if(!r(p))r(p)=build();
		change(r(p),mid+1,r,pos,t);
	}
	if(!l(p)){
		h(p)=h(r(p));
		dat(p)=dat(r(p));
	}
	if(!r(p)){
		h(p)=h(l(p));
		dat(p)=dat(l(p));
	}
	if(l(p)&&r(p)){
		h(p)=merge(dis,h(l(p)),h(r(p)));
		dat(p)=max(dis,max(dat(l(p)),dat(r(p))));
	}
}
void solve(){
	cnt=tot=ts=0;n=1;
	scanf("%d%d",&m,&col[1]);
	for(int i=1;i<=m;i++){
		int op,x,c,z;
		scanf("%d",&op);
		if(op&1){
			scanf("%d%d",&x,&c);
			q[i]=(rec){1,x,c,0};
		}
		else{
			++n;
			scanf("%d%d%d",&x,&c,&z);
			q[i]=(rec){0,n,c,z};
			add(x,n,z);add(n,x,z);
		}
		if(!rt[c])rt[c]=build();
	}
	dfs(1,0);
	init();
	rt[0]=build();
	rt[col[1]]=build();
	change(rt[0],1,m,col[1],mp(1,1));
	insert(rt[col[1]],1,n,1,mp(1,1));
	for(int i=1;i<=m;i++){
		int op=q[i].op,x=q[i].x,c=q[i].c;
		if(op&1){
			insert(rt[col[x]],1,n,x,mp(0,0));
			pair<int,int> t=h(rt[col[x]]);
			change(rt[0],1,m,col[x],t);
		}
		col[x]=c;
		insert(rt[col[x]],1,n,x,mp(x,x));
		pair<int,int> t=h(rt[col[x]]);
		change(rt[0],1,m,col[x],t);
		printf("%lld\n",dat(rt[0]));
	}
	for(int i=1;i<=n;i++)head[i]=col[i]=0;
	for(int i=0;i<=m;i++)rt[i]=0;
	for(int i=1;i<=cnt;i++)
		l(i)=r(i)=dat(i)=0,h(i)=mp(0,0);
}
int main(){
	for(int i=2;i<N<<1;i++)lg[i]=lg[i>>1]+1;
	scanf("%d",&T);
	while(T--)solve();
	return 0;
}
```

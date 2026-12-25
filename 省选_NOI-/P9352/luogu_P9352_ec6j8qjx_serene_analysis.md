观察发现猫离开一个点 $x$ 之后不可能再回到 $x$，于是这个点将原树划分为了若干连通块。可以发现存在一种最优方案使得我们在 $x$ 时不会往我们要去的连通块放障碍物，证明是简单的，讨论一下要去的联通块的最大点放不放即可，这里略去。那么假如我们确定了要去的联通块是哪个，我们的最优决策就是堵住其他的子树之后再往当前点放障碍物。于是做一个类似点分治的过程就能做到 $\mathcal{O}(n^2)$，如下方代码所示。

```cpp
int pl[maxn];
bool vis[maxn];
int rt;
void findr(int x,int f){
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(vis[v]||v==f)continue;
		findr(v,x);
	}
	if(!rt||pl[x]>pl[rt])rt=x;
	return;
}
ll tian(int x){
	vis[x]=true;
	ll ret=0;
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(vis[v])continue;
		rt=0,findr(v,x),ret=std::max(ret,dis(rt,x)+tian(rt));
	}
	return ret;
}
//namespace burningContract
```

思考一下这个过程究竟是什么样的。把代码中算答案部分的 $x$ 和 $rt$ 连边会形成一个树形结构，我们只要知道这棵树的形态即可算出答案，而一个点 $v$ 的父亲是 $x$ 的条件是 $x$ 是满足 $P_x \gt P_v$ 且 $x$ 到 $v$ 路径上没有比 $v$ 更大的权值的点中 $P$ 最小的点，点分治即可做到 $\mathcal{O}(n \log^2 n)$。然后你发现这个就是 kruskal 重构树。

```cpp
#include<algorithm>
#include<cassert>
#include<cstdio>
#include<vector>
#include<set>
namespace burningContract{
//bool mbeg;
int read(){
	int x=0;
	char ch=getchar();
	while(ch>'9'||ch<'0')ch=getchar();
	while(ch>='0'&&ch<='9')x=x*10+ch-48,ch=getchar();
	return x;
}
typedef long long ll;
const int maxn=2e5+5;
const int edgm=maxn*2+5;
struct edge{int to,next;}qxx[edgm];
int qxx_cnt,h[maxn];
void add(int x,int y){
	qxx[++qxx_cnt]=(edge){y,h[x]},h[x]=qxx_cnt;
	return;
}
int d[maxn],fa[maxn],size[maxn],hson[maxn];
void divide(int x,int f){
	d[x]=d[f]+1,fa[x]=f,size[x]=1;
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(v==f)continue;
		divide(v,x),size[x]+=size[v];
		if(size[v]>size[hson[x]])hson[x]=v;
	}
	return;
}
int top[maxn];
void topen(int x,int tp){
	top[x]=tp;
	if(hson[x])topen(hson[x],tp);
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(v==fa[x]||v==hson[x])continue;
		topen(v,v);
	}
	return;
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(d[top[x]]<d[top[y]])std::swap(x,y);
		x=fa[top[x]];
	}
	return d[x]<d[y]?x:y;
}
int dis(int x,int y){return d[x]+d[y]-2*d[lca(x,y)];}
int n;
int pl[maxn];
bool vis[maxn];
int mx[maxn];
int rt,tot;
void findr(int x,int f){
	size[x]=1,mx[x]=0;
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(vis[v]||v==f)continue;
		findr(v,x),size[x]+=size[v],mx[x]=std::max(mx[x],size[v]);
	}
	mx[x]=std::max(mx[x],tot-size[x]);
	if(!rt||mx[x]<mx[rt])rt=x;
	return;
}
struct pii{
	int v,id;
	friend bool operator<(pii now,pii oth){return now.v==oth.v?now.id<oth.id:now.v<oth.v;}
};
std::set<pii>apr;
void put(int x,int f,int gmx){
	gmx=std::max(gmx,pl[x]);
	if(gmx==pl[x])apr.insert((pii){pl[x],x});
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(v==f||vis[v])continue;
		put(v,x,gmx);
	}
	return;
}
int lfa[maxn];
void go(int x,int f,int gmx,int st){
	gmx=std::max(gmx,pl[x]);
	if(gmx==pl[x]&&!apr.empty()&&std::prev(apr.end())->v>=pl[x]){
		auto dt=apr.lower_bound((pii){pl[x],-1});
		if(dt!=apr.end()){
			int gf=dt->id;
			if(!lfa[x]||pl[gf]<pl[lfa[x]])lfa[x]=gf;
		}
	}
	if(gmx==pl[st]){
		int gf=st;
		if(!lfa[x]||pl[gf]<pl[lfa[x]])lfa[x]=gf;
	}
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(v==f||vis[v])continue;
		go(v,x,gmx,st);
	}
	return;
}
int son[maxn],scnt;
void tian(int x){
	vis[x]=true,scnt=0,apr.clear();
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(vis[v])continue;
		son[++scnt]=v;
	}
	for(int i=1;i<=scnt;i++)go(son[i],x,pl[x],x),put(son[i],x,pl[x]);
	auto dt=apr.lower_bound((pii){pl[x],-1});
	if(dt!=apr.end()){
		int gf=dt->id;
		if(!lfa[x]||pl[gf]<pl[lfa[x]])lfa[x]=gf;
	}
	std::reverse(son+1,son+scnt+1),apr.clear();
	for(int i=1;i<=scnt;i++)go(son[i],x,pl[x],x),put(son[i],x,pl[x]);
//	printf("x=%d,lfa[x]=%d\n",x,lfa[x]);
	for(int i=h[x];i;i=qxx[i].next){
		int v=qxx[i].to;
		if(vis[v])continue;
		findr(v,x),tot=size[v],rt=0,findr(v,x),tian(rt);
	}
	return;
}
std::vector<int>dw[maxn];
ll decide(int x){
	ll ret=0;
	for(int v:dw[x])ret=std::max(ret,dis(v,x)+decide(v));
	return ret;
}
//bool mend;
signed main(){
//	fprintf(stderr,"%lld",&mbeg-&mend);
	n=read();
	for(int i=1;i<=n;i++)pl[i]=read();
	for(int i=2;i<=n;i++){
		int x=read(),y=read();
		add(x,y),add(y,x);
	}
	divide(1,0),topen(1,0),tot=n,findr(1,0),tian(rt);
	int nrt=std::max_element(pl+1,pl+n+1)-pl;
	for(int i=1;i<=n;i++)if(i!=nrt)/*printf("lfa[%d]=%d\n",i,lfa[i]),*/dw[lfa[i]].push_back(i);
	printf("%lld",decide(nrt));
	return 0;
}
//namespace burningContract
}
signed main(){return burningContract::main();}
```

感谢你的阅读。

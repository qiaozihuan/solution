# Solution
前言：本题存在 Kruskal 重构树、树剖套平衡树（非 LCT）等做法，但实现相对复杂，SATT 做法则比较困难，这里讲解相对简单的平衡树做法。

两个贪心策略其实交一发暴力就得证了，但题解显然不能这么写，于是出题人来进行简要的证明。

首先不考虑产生的价值，单论最小化疲惫度，显然边权降序是最优的。

考虑一条删边序列上第 $i$ 条边 $e_i$ 与第 $j$ 条边 $e_j$，交换他们将会使最后的总疲惫度变化 $-(i-j)(c_{e_i}-c_{e_j})$。于是可得边权降序删边最优。

然后我们不考虑疲惫度，单论最大化价值。

考虑一条删边序列上第 $i$ 条边 $e_i$ 与第 $j$ 条边 $e_j$，不考虑这次交换操作对其余任何边的影响。

* 倘若两条边此时不在同一连通块，显然不会对答案产生影响。

* 否则，我们规定先删除 $e_i$ 后将原连通块分成的两个连通块分别为 $L,R$ 并规定 $e_j\in E_L$；先删除 $e_j$ 后产生的两个连通块中不包含边 $e_i$ 的连通块为 $T$。

  * 先删 $e_i$ 时两次删边操作对答案的贡献为：
    $$
    2c_{e_i}|V_L||V_R|+2c_{e_j}|V_T|(|V_L|-|V_T|)\\
    =2c_{e_i}|V_L||V_R|+2c_{e_j}|V_T||V_L|-2c_{e_j}|V_T|^2
    $$

  * 先删 $e_j$ 时两次删边操作对答案的贡献为：
    $$
    2c_{e_j}|V_T|(|V_L|+|V_R|-|V_T|)+2c_{e_i}(|V_L|-|V_T|)|V_R|\\
    =2c_{e_i}|V_L||V_R|+2c_{e_j}|V_T||V_L|-2c_{e_j}|V_T|^2+2c_{e_j}|V_T||V_R|-2c_{e_i}|V_T||V_R|
    $$

  * 从先删 $e_i$ 方案转变为先删 $e_j$ 方案将会使答案变化：
    $$
    2|V_T||V_R|(c_{e_j}-c_{e_i})
    $$

  于是在不考虑对其他边的影响时，先删边权大的边必然不劣。然后我们发现交换删边序列上相邻的两条边对其他边没有影响，因此我们可以证明边权降序删边不劣。一个证明方法是对于任意一条删边序列考虑像选择排序那样每次把当前最大的边移到未固定的最前面，一路交换下去一直都会产生正的贡献。

综合考虑上面两个贪心策略，只需要按边权降序删边并在此基础上尽量先删先输入的边即可。于是我们就有了删边策略。

然后考虑如何实现单点修改。不难发现，我们必须知道修改的那个点的点权，否则无法更新答案。所以我们必须实现删边与题目中描述的连通块点权修改及单点点权修改操作。这显然需要一种动态树实现。

考虑把原树强制转化为有根树（森林），维护原树（森林）的某个序以转化成区间操作，考虑使用平衡树动态维护 DFS 序。我们需要实现子树修改、单点修改以及把一个子树独立出来的操作。

单点修改是简单的，但是子树修改就不能用 DFS 序实现了，有两种实现方式，一种是套一个树剖维护子树大小，但常数略大，可能被卡，这里讲解另一种。

我们考虑略加修改 DFS 序，令遍历完以节点 $x$ 为根的子树后往序列里再加一个 $x$，这样我们就能通过两个 $x$ 得知以 $x$ 为根的子树所代表区间了，具体实现上，我们第二次往序列中加入 $x$ 时加入 $x+n$ 以与起始点区分。

那么我们就需要实现平衡树上通过两个边界节点编号分裂出它们中间的那一段以实现把一个子树独立出来的操作。

下面以 FHQ-Treap 为例进行讲解。

我们考虑实现根据节点编号得到节点当前在序列中的位置，可以考虑额外维护每个节点的父节点。这样就可以每次暴力跳父节点并更新所求节点左侧的节点数来得到答案。

然后把这棵子树直接接到整个森林序列最后即可，它就代表独立的一棵树了。但还有常数更小的做法，独立出来的子树序列不接回去，然后每次删边时暴力跳父节点找到在平衡树上的根。

其实连边操作也很好搞，但是这道题不用。

同时，由于我们每次操作后都要得到所有点权之和，我们要每次动态更新答案。

一次删边产生的答案其实就是 $2c_{e_i}|V_L||V_R|$，定义同贪心证明部分。然后单点修改的贡献直接新值与原值相减即可。这样我们还需要子树大小，其实表示在上述序中也就是区间长度减半（每个点都出现了两次），无需额外维护信息。

# Code

这里只给出关键部分代码，省略缺省源，供参考实现思路。

```cpp
auto rnd=mt19937(time(0));
struct fhqtreap{
    struct node{
        int lson,rson,fa;
        int siz;
        int pri;
		ll val,lzv;
		int grd=1,lzg;
        node(){siz=1,pri=rnd();}
    }ns[N<<1];
    fhqtreap(){ns[0].siz=0;}
    inline void update(int x){
        ns[x].fa=0;
        ns[x].siz=ns[ns[x].lson].siz+1+ns[ns[x].rson].siz;
        ns[ns[x].lson].fa=ns[ns[x].rson].fa=x;
    }
    inline void pushdown(int x){
		if(ns[x].lzg){
			ns[ns[x].lson].lzg=ns[ns[x].lson].grd=ns[x].lzg;
			ns[ns[x].rson].lzg=ns[ns[x].rson].grd=ns[x].lzg;
			ns[x].lzg=0;
		}
		ns[ns[x].lson].val+=ns[x].lzv,ns[ns[x].lson].lzv+=ns[x].lzv;
		ns[ns[x].rson].val+=ns[x].lzv,ns[ns[x].rson].lzv+=ns[x].lzv;
		ns[x].lzv=0;
    }
    inline void split(int x,int k,int &rta,int &rtb){
        if(!x)return rta=rtb=0,void();
        pushdown(x);
        if(k>ns[ns[x].lson].siz)rta=x,split(ns[x].rson,k-ns[ns[x].lson].siz-1,ns[x].rson,rtb);
        else split(ns[x].lson,k,rta,ns[x].lson),rtb=x;
        update(x);
    }
    inline void merge(int a,int b,int &rt){
        if(!a||!b)return rt=a+b,void();
        if(ns[a].pri>ns[b].pri){
            pushdown(a);
            merge(ns[a].rson,b,ns[a].rson);
            update(a);rt=a;
        }else{
            pushdown(b);
            merge(a,ns[b].lson,ns[b].lson);
            update(b);rt=b;
        }
    }
	inline void flush(int idx){
        vec<int> v;
		for(;ns[idx].fa;idx=ns[idx].fa)v.pub(ns[idx].fa);
		per(i,v.size()-1,0)pushdown(v[i]);
	}
    inline int getrnk(int idx){
		int res=ns[ns[idx].lson].siz+1;
		while(ns[idx].fa){
			if(idx==ns[ns[idx].fa].rson)res+=ns[ns[ns[idx].fa].lson].siz+1;
			idx=ns[idx].fa;
		}
        return res;
    }
    inline int getrt(int idx){
		while(ns[idx].fa)idx=ns[idx].fa;
        return idx;
    }
}fhq;

int n,rt;
vec<int> g[N];
struct edge{int u,v,id;ll c;};
vec<edge> vc;
ll ans,lans,tans;

int fa[N];
void dfs(int now){
	fhq.merge(rt,now,rt);
	for(auto nxt:g[now]){
		if(nxt==fa[now])continue;
		fa[nxt]=now;
		dfs(nxt);
	}
	fhq.merge(rt,now+n,rt);
}

int main(){
	read(n);
	repl(i,1,n){
		int u=read(),v=read(),c=read();
		g[u].pub(v);
		g[v].pub(u);
		vc.pub({u,v,i,c});
	}
	dfs(1);
	sort(vc.begin(),vc.end(),[](edge a,edge b){return (a.c!=b.c?a.c>b.c:a.id<b.id);});
	for(auto e:vc){
		int rt=fhq.getrt(e.u);
		if(e.v==fa[e.u])swap(e.u,e.v);
		fhq.flush(e.u);
		e.u=fhq.ns[e.u].grd;
		int a,b,c,l,m,r;
		fhq.split(rt,fhq.getrnk(e.u)-1,a,b);
		fhq.split(b,fhq.getrnk(e.u+n),b,c);
		fhq.split(b,fhq.getrnk(e.v)-1,l,m);
		fhq.split(m,fhq.getrnk(e.v+n),m,r);
		fhq.merge(l,r,b);
		fhq.ns[m].lzg=fhq.ns[m].grd=e.v;
		fhq.ns[b].val+=(fhq.ns[m].siz>>1)*e.c;
		fhq.ns[b].lzv+=(fhq.ns[m].siz>>1)*e.c;
		fhq.ns[m].val+=(fhq.ns[b].siz>>1)*e.c;
		fhq.ns[m].lzv+=(fhq.ns[b].siz>>1)*e.c;
		tans+=e.c*(fhq.ns[m].siz>>1)*(fhq.ns[b].siz>>1)<<1;
		fhq.merge(a,b,b),fhq.merge(b,c,rt);
		int u=read()^lans;ll w=read()^lans;
		fhq.flush(u);
		ans^=(lans=(tans+=w-fhq.ns[u].val));
		fhq.ns[u].val=w;
	}
	write(ans);
	return 0;
}
```

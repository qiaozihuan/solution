![](https://cdn.luogu.com.cn/upload/image_hosting/i64o9yh8.png)

这题居然还能写题解。

我们发现如果去掉颜色数就是很模板的 LCT 维护。观察数据范围发现颜色数极少，考虑对每种颜色开一棵 LCT 维护。

对于改颜色操作，有很多方式可以维护，这里考虑一个点同一种颜色的边至多只有两条所以选择了 `pair` 维护每个点每种颜色的边。

（以上为原题解）

---

如果不会 LCT 请先出门左转 [OI wiki](https://oi-wiki.org/ds/lct/)。

所以对于单种颜色我们该如何使用 LCT 维护？

对于 0 操作（修改点权），我们考虑把这个点转到 Splay 的根上进行修改，这样就会影响到 Splay 中的其他节点，`access` 再 `splay` 即可。

对于 1 操作，我们需要考虑如何判断非法情况。对于 `No such edge.`，由于我们已经使用 `pair` 存下了节点相连的所有边，之间遍历查询是否有边即可。`Error 1` 可以通过判断 $u,v$ 新颜色的 `pair` 是否已经满了解决；`Error 2` 可以在新颜色的 LCT 上查询两个点是否连通。对于合法情况，由于我们开了颜色数棵 LCT，直接在原颜色的 LCT 上 `cut` 断开边、在新颜色的 LCT 上 `link` 连接边。（直接说相对繁琐，可以参考代码，虽然代码也写得很繁琐就是了 qaq）

对于 2 操作，在对应颜色上 `split` 把链拿出来查询即可。

总时间复杂度应该是 $\mathcal{O}(C \times (n+k \log n))$，跑的还是比较快的。

```cpp
#define il inline
const int C=10;
struct LCT {
	static const int S=1e4+5;
	int ch[S][2],fa[S],val[S],mx[S]; bool tag[S];
	#define lc(p) ch[(p)][0]
	#define rc(p) ch[(p)][1]
	#define isroot(p) ((lc(fa[p])^(p))&&(rc(fa[p])^(p)))
	il void pushup(int p) {mx[p]=max(max(mx[lc(p)],mx[rc(p)]),val[p]);}
	il void shift(int p) {
		if(!tag[p]) return ;
		if(lc(p)) tag[lc(p)]^=1,swap(lc(lc(p)),rc(lc(p)));
		if(rc(p)) tag[rc(p)]^=1,swap(lc(rc(p)),rc(rc(p)));
		tag[p]=0;
	}
	il void turn(int p) {
		int q=fa[p],r=fa[q],k=(rc(q)==p);
		if(!isroot(q)) ch[r][rc(r)==q]=p;
		ch[q][k]=ch[p][k^1],fa[ch[p][k^1]]=q;
		ch[p][k^1]=q,fa[q]=p,fa[p]=r;
		pushup(q),pushup(p);
	}
	il void fresh(int p) {if(!isroot(p)) fresh(fa[p]); shift(p);}
	il void splay(int p) {
		fresh(p); for(int q,r;!isroot(p);turn(p))
			if(r=fa[q=fa[p]],!isroot(q)) turn(((rc(r)==q)^(rc(q)==p))?p:q);
	}
	il int access(int p) {int t=0; for(;p;p=fa[t=p]) splay(p),rc(p)=t,pushup(p); return t;}
	il void makeroot(int p) {p=access(p),splay(p),tag[p]^=1,swap(lc(p),rc(p));}
	il void link(int u,int v) {makeroot(u),splay(u),fa[u]=v;}
	il void split(int u,int v) {makeroot(u),access(v),splay(v);}
	il void cut(int u,int v) {makeroot(u),access(v),splay(v),lc(v)=fa[u]=0;}
	il int find(int p) {for(access(p),splay(p),shift(p);lc(p);shift(p=lc(p))); return p;}
	il void modify(int p,int w) {makeroot(p),splay(p),val[p]=w,pushup(p);}
} lct[C];

using pii=pair<int,int>;
#define fi first
#define se second
const int N=1e5+5,M=1e5+5;
int n,m,col,q; pii edg[N][C];

il int read() {
	int x=0,ch=getchar();
	while(!isdigit(ch)) ch=getchar();
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch&15);
	return x;
}

int main() {
#ifdef LinkCatTree
	freopen("tmp.in","r",stdin);
#else
#endif

	n=read(),m=read(),col=read(),q=read();
	for(int i=1,w;i<=n;i++) {w=read(); for(int c=0;c<col;c++) lct[c].val[i]=w;}
	for(int i=1,u,v,c;i<=m;i++) {
		u=read(),v=read(),c=read(),lct[c].link(u,v);
		edg[u][c].fi?(edg[u][c].se=v):(edg[u][c].fi=v);
		edg[v][c].fi?(edg[v][c].se=u):(edg[v][c].fi=u);
	}
	for(int _=0;_<q;_++) {
		int opt=read();
		if(!opt) {
			int p=read(),w=read();
			for(int c=0;c<col;c++) lct[c].modify(p,w);
		}
		if(opt==1) {
			int u=read(),v=read(),c=read();
			int ini=0; for(;ini<col;ini++) if((edg[u][ini].fi==v)||(edg[u][ini].se==v)) break ;
			if(ini==col) {printf("No such edge.\n"); continue ;}
			if(ini==c) {printf("Success.\n"); continue ;}
			if(edg[u][c].se||edg[v][c].se) {printf("Error 1.\n"); continue ;}
			if(lct[c].find(u)==lct[c].find(v)) {printf("Error 2.\n"); continue ;}
			lct[c].link(u,v),lct[ini].cut(u,v);
			edg[u][c].fi?(edg[u][c].se=v):(edg[u][c].fi=v);
			edg[v][c].fi?(edg[v][c].se=u):(edg[v][c].fi=u);
			edg[u][ini]=(edg[u][ini].fi==v)?(pii){edg[u][ini].se,0}:(pii){edg[u][ini].fi,0};
			edg[v][ini]=(edg[v][ini].fi==u)?(pii){edg[v][ini].se,0}:(pii){edg[v][ini].fi,0};
			printf("Success.\n");
		}
		if(opt==2) {
			int c=read(),u=read(),v=read();
			if(lct[c].find(u)!=lct[c].find(v)) printf("-1\n");
			else lct[c].split(u,v),printf("%d\n",lct[c].mx[v]);
		}
	}
	return 0;
}
```

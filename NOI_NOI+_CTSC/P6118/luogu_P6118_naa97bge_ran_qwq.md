中译中一下，独特的意思是深度唯一。

考虑拉出以 $u$ 为根的最长链，那么对 $u$ 来说独特的点一定在最长链上（否则在最长链上能找到对应深度的点，若不能与最长链的定义矛盾）。

设这条最长链的另一端为 $t$。根据直径的结论，$t$ 为直径的一端。

即上文的结论可转化为：对 $u$ 来说独特的点在任一直径的一端到 $u$ 的路径上。我们已经缩小了范围，不用对每个 $u$ 找最长链来算，只需要以直径的两端为根进行 dfs 即可。在此情况下，只有 $u$ 的祖先才能成为独特点。

在 dfs 的过程中，动态维护独特点的集合，同时用桶维护每种颜色出现次数，以及维护颜色种类数。

预处理每个点 $u$ 的最长链 $fi_u$ 和次长链 $se_u$。

考虑从 $fa$ 移动到 $u$，独特点集合的变化。分两种情况：

1. $v$ 是 $u$ 的长儿子（最长链所在儿子）。那么如果集合中一点 $w$，$\operatorname{dist}(u,w)\le se_u$，可以以 $v$ 为根，取次长链，它的长度都比 $\operatorname{dist}(u,w)$ 大，所以 $w$ 以后都不可能成为独特点（$u$ 有两个分叉，一支是 $w$ 另一支是次长链）。那么我们把这些 $w$ 删掉。
2. $v$ 不是 $u$ 的长儿子。那么如果集合中一点 $w$，$\operatorname{dist}(u,w)\le fi_u$，可以以 $v$ 为根，取最长链，它的长度都比 $\operatorname{dist}(u,w)$ 大，所以 $w$ 以后都不可能成为独特点（$u$ 有两个分叉，一支是 $w$ 另一支是最长链）。那么我们把这些 $w$ 删掉。

这里建议画图好好理解一下。

可以先遍历限制不那么紧的长儿子，再遍历其他儿子。

所以，整个过程是这样子的，就是其他题解所述的七步：

1. 加入父节点。
2. 删除长度 $\le$ 次长链长度的 $w$。
3. 遍历长儿子。
4. 删除长度 $\le$ 最长链长度的 $w$。
5. 记录答案（两次 dfs 取 max）。
6. 遍历其他儿子。
7. 删除父节点，回溯。

由于加入都是在最后加入，删除都是删最近加入的后面一段，后进先出，所以维护集合可以用栈。

```cpp
int n,m,id,mx,s,t,cr,tp,a[N],hd[N],d[N],b[N],st[N],as[N]; pii fi[N],se[N];
struct EDGE {int to,ne;} e[N*2];
il void add(int u,int v) {e[++id]={v,hd[u]},hd[u]=id;}
void dfs1(int u,int fa,int ds,int &rt) {
	if(ds>mx) mx=ds,rt=u;
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) dfs1(v,u,ds+1,rt);
}
void dfs2(int u,int fa) {
	d[u]=d[fa]+1,fi[u]={d[u],u},se[u]={-INF,0};
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa) {
		dfs2(v,u);
		if(fi[v].fir>fi[u].fir) se[u]=fi[u],fi[u]={fi[v].fir,v};
		else if(fi[v].fir>se[u].fir) se[u]={fi[v].fir,v};
	}
}
il void add(int u) {cr+=!b[a[st[++tp]=u]]++;}
il void del() {cr-=!--b[a[st[tp--]]];}
void dfs3(int u,int fa) {
	if(fa) add(fa);
	for(;tp&&d[st[tp]]>=d[u]*2-se[u].fir;) del();
	if(fi[u].sec!=u) dfs3(fi[u].sec,u);
	for(;tp&&d[st[tp]]>=d[u]*2-fi[u].fir;) del();
	cmax(as[u],cr);
	for(int i=hd[u],v;i;i=e[i].ne) if((v=e[i].to)!=fa&&v!=fi[u].sec) dfs3(v,u);
	if(fa&&st[tp]==fa) del();
}
void QwQ() {
	n=rd(),m=rd();
	for(int i=1,u,v;i<n;i++) u=rd(),v=rd(),add(u,v),add(v,u);
	for(int i=1;i<=n;i++) a[i]=rd();
	dfs1(1,0,1,s),mx=0,dfs1(s,0,1,t),dfs2(s,0),dfs3(s,0);
	dfs2(t,0),dfs3(t,0);
	for(int i=1;i<=n;i++) wr(as[i],"\n");
}
```

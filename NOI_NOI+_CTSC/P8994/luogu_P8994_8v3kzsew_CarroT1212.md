+ 关键词：博弈论，dfs 序，树状数组，01 Trie，树上差分。

可能是学 OI 以来遇到的成分最复杂的题。记一下。

感觉比[不远处的某个黑](https://www.luogu.com.cn/problem/P8990)难多了。

### 初步转化

考虑普通问题怎么做。可以转化为 Nim 游戏，也就是分成 $\sum a_i$ 堆石子，每堆石子对应一个棋子，石子个数是**棋子到最远的叶子结点的距离**，每次拿掉石子都是在向叶子结点靠近。那就设 $dis_{i,j}$ 为 $i$ 作根时 $j$ 到子树内最远叶子的距离。于是我们只关心 $a_i$ 的奇偶性了，也就是只剩 $0,1$。先手必胜仅当 $\bigoplus (a_i\bmod 2) dis_{root,i}\neq0$。

从这里开始就没博弈论什么事了。

### 修改

然而特殊能力和强制在线修改查询出现了！并且令 $a_i$ 为其模 $2$ 的值。

设点 $i$ 作根时，$nim_i=\bigoplus a_j\times dis_{i,j}$。假设此时 $R$ 作根，如果我们知道了目前的 $nim_R$，那么如果让后手不管把棋子放哪里都先手必胜，那就需要 $nim_R>dis_{R,R}$，也就是**后手放哪都无法把现在这个 $nim_R$ 给消成 $0$**。

这要求我们动态维护所有 $nim_i$。假设 $1$ 作根，发现放一个棋子的操作相当于是这样的：

+ 对于这个棋子所在点的**子树内**的 $R$，$nim_R$ 要异或上这个棋子到**子树外**最远叶子节点的距离。
+ 对于**子树外**的 $R$，$nim_R$ 要异或上棋子到**子树内**最远叶子的距离。

可以预处理好每个点的两条可能的链，通过 dfs 序转成区间问题，然后用树状数组维护区间异或单点查，解决了。有个 trick 就是树状数组更新的时候在外面带个全局异或，这样只用管中间子树区间里的异或值了，减小了一点码量和常数。

### 查询

然而还有一个很恶心的就是我们要统计 $R$ 以及它连接的所有点的答案。这咋搞啊？

恶心的其中一个原因是与 $R$ 相邻的 $R'$ 的 $dis_{R',R'}$ 不同，我们没法把连接的点的 $nim$ 信息对于同一个 $dis$ 打包算出来。但是想到一个问题：它们会差很多吗？稍微推一推就可以发现另一个重要性质：$dis_{R',R'}\in[dis_{R,R}-1,dis_{R,R}+1]$，也就是**每次询问覆盖的点最多只有三种** $dis$！枚举这三种 $dis$，对于 $dis$ 等于枚举值的相邻点，一起找出大于它的个数即可。这就相当于 $dis$ 是固定的，好搞很多啊。

然后考虑具体怎么处理。首先查询点它自己和它的父亲完全可以直接单独判断，所以现在只有儿子的问题了。显然直接求儿子的值是不可取的，得打包到父亲一起算，考虑怎么把**查询点和它的儿子的值之间的关系**描述出来。

又意识到这么一个问题：每次修改是将 $nim$ 值分成两段分别进行区间异或，而这么做有个特点，就是每一部分中的元素之间的**异或关系**（即一个 $nim$ 异或上什么数等于另一个 $nim$）**并没有变化**，只是修改的 $x$ 和它的父亲 $fa_x$ 之间出现了一点差别。

那我们就可以把这个差别记在父亲上，如果后面查询到了这个父亲，我们就直接把这些差分拿出来，通过**把记录下来的差分异或上父亲的 $nim$ 值直接得到它的儿子信息**，就不需要对每个儿子去求 $nim$ 值。这样得到的 $nim$ 再去统一判断大小会容易些。

具体的，可以在每个点开三棵 01 Trie 实现，三棵分别对应三种不同的 $dis$，每个 Trie 里面塞位于这个点上的差分信息，查询的时候看上面有多少个值异或上这个点的 $nim$ 之后能大于目前的 $dis$ 值，这是比较好搞的。

于是我们做完了。$O((n+q)\log n)$，卡的有点紧。

```cpp
int n,m,a[N];
int dfn[N],cnn,sz[N],fa[N];
int mx[N],cx[N],mp[N];
int rt[N][3],now[N];
vector<int> e[N];
struct bit {
	int c[N],all;
	void rox(int x,int y) { for (;x<=n;x+=x&-x) c[x]^=y; }
	void mdf(int l,int r,int x) { rox(l,x),rox(r+1,x); }
	int que(int x) { int ret=0; for (;x;x-=x&-x) ret^=c[x]; return ret^all; }
} bt;
struct tri {
	int t[N*23][2],c[N*21],cnn;
	void ins(int &p,int x,int d=20) {
		if (!p) p=++cnn;
		c[p]++;
		if (d<0) return;
		ins(t[p][x>>d&1],x,d-1);
	}
	void del(int &p,int x,int d=20) {
		if (!p) return;
		c[p]--;
		if (d<0) return;
		del(t[p][x>>d&1],x,d-1);
	}
	int que(int p,int x,int y,int d=20) {
		if (!p||d<0) return 0;
		if (y>>d&1) return que(t[p][x>>d&1^1],x,y,d-1);
		else return c[t[p][x>>d&1^1]]+que(t[p][x>>d&1],x,y,d-1);
	}
} tr;
void dfs1(int p,int f) {
	dfn[p]=++cnn,fa[p]=f,sz[p]=1;
	for (int i:e[p]) if (i!=f) {
		dfs1(i,p),sz[p]+=sz[i];
		if (mx[i]+1>mx[p]) cx[p]=mx[p],mx[p]=mx[i]+1,mp[p]=i;
		else if (mx[i]+1>cx[p]) cx[p]=mx[i]+1;
	}
}
void dfs2(int p,int f) {
	if (f) {
		if (mp[f]!=p) {
			if (mx[f]+1>mx[p]) cx[p]=mx[p],mx[p]=mx[f]+1,mp[p]=f;
			else if (mx[f]+1>cx[p]) cx[p]=mx[f]+1;
		}
		else {
			if (cx[f]+1>mx[p]) cx[p]=mx[p],mx[p]=cx[f]+1,mp[p]=f;
			else if (cx[f]+1>cx[p]) cx[p]=cx[f]+1;
		}
	}
	for (int i:e[p]) if (i!=f) dfs2(i,p),tr.ins(rt[p][mx[i]-mx[p]+1],0);
}
void chg(int p) {
	int tmp=mx[p]^cx[p];
	if (mp[p]!=fa[p]) bt.all^=mx[p],p=mp[p];
	else bt.all^=cx[p];
	bt.mdf(dfn[p],dfn[p]+sz[p]-1,tmp);
	if (fa[p]) {
		tr.del(rt[fa[p]][mx[p]-mx[fa[p]]+1],now[p]);
		now[p]^=tmp;
		tr.ins(rt[fa[p]][mx[p]-mx[fa[p]]+1],now[p]);
	}
}
void mian() {
	scanf("%d%d",&n,&m);
	for (int i=1,x,y;i<n;i++) scanf("%d%d",&x,&y),e[x].pb(y),e[y].pb(x);
	dfs1(1,0),dfs2(1,0);
	for (int i=1;i<=n;i++) {
		scanf("%d",&a[i]),a[i]&=1;
		if (a[i]) chg(i);
	}
	for (int i=1,x,y,res,z;i<=m;i++) {
		scanf("%d%d",&x,&y),chg(x);
		z=bt.que(dfn[y]);
		res=z>mx[y];
		if (fa[y]) res+=bt.que(dfn[fa[y]])>mx[fa[y]];
		for (int j=-1;j<=1;j++) res+=tr.que(rt[y][j+1],z,mx[y]+j);
		cout<<res<<"\n";
	}
}
```

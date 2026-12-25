~~AI 没有场切这题，能做出来你就是人类的荣光。~~ 思路和官解略有不同。

第一反应是上 [Tree MST](https://www.luogu.com.cn/problem/AT_cf17_final_j) 的点分治把有效边集降到 $O(n\log n)$ 级别，但是带修不了一点。不过简化边集的思路还是比较有参考意义的。再手玩观察一下性质。

充分手玩后会出现一个思路：只保留图中每个点向树上离它最远的点连的边。容易感受到这 $n$ 条边中一定有 $n-1$ 条可以形成最大生成树。证明考虑调整（如果我能连远的为什么要连近的？）或者直接按官解套 Boruvka。

那多出来的那条边是什么？可以意识到，$n$ 条边里，这棵树的某条直径端点 $s,t$ 一定互相朝对方连边导致 $(s,t)$ 出现了两次，所以不在最大生成树里的那条边一定就是被多连了一次的 $(s,t)$。那么生成树的边权和就是，树上每个点到最远点的距离之和，减去直径长度。

赛时到这里莫名不知道怎么维护坐牢到了最后 1h，然后猛然回忆起了几个 trick 一拍脑袋 30min 想写调完过了。

+ 树上距离一个点 $p$ 最远的点 $x$，一定是直径两个端点 $s,t$ 之一。
+ 树上每条 $p\to x$ 的路径一定都经过了直径中点 $m$。（每条直径的 $m$ 都相同，$m$ 可能在边中间）

也就是每条 $p\to x$ 路径是 $p\to m\to x$，其中 $m\to x$ 一定是直径的一半。那么此题就只用维护加点过程中，$s,t,m$ 在哪里，以及 $m$ 到每个点的距离之和，就可以求出答案了。

为了规避 $m$ 在边中间的阴间情况，可以先在每条边中间塞一个虚点，但算直径的时候只考虑已加入的实点。于是 $m$ 一定在整点上，输出的时候答案减半就好。然后再从裤裆里掏出两个结论：

+ 每次加叶子，一定存在某条新的直径满足至少有一个端点和之前的直径相同。
+ $m$ 每次最多移动一条（加了虚点之后的）边。

尝试反证感受一下就很对了。做的时候考虑每次加叶子导致的变化。假设现在已知了 $s,t,m$ 和答案。

用第一个结论更新直径。加入叶子 $x$ 就枚举一下原本的直径是 $s$ 还是 $t$ 没变，然后算下 $x$ 到它距离，如果距离超过原来的直径就说明这是新直径。根据新直径算出 $m$ 的新位置 $m'$。

用第二个结论更新答案。如果 $m'$ 是 $m$ 的儿子，那么肯定是 $m'$ 子树里所有点的距离 $-1$，其余 $+1$。$m'$ 是 $m$ 父亲同理。把加完点的树离线下来，树状树组维护此时每棵子树里加了几个点即可。

于是可以大常数 $O((n+q)\log n)$ 地通过。感觉这么做还是比较好写的。

```cpp
const ll J=1e18,N=8e5+7,K=20;
ll n,q,cnn,b[N],fa[N][K],dep[N],dfn[N],dfm[N],co[N];
ll s,t,md,dia,ans;
vector<ll> e[N];
struct edg { ll x,y,z; };
struct bit {
	ll c[N];
	void add(ll x,ll y) { for (;x<=cnn;x+=x&-x) c[x]+=y; }
	ll que(ll x) { ll ret=0; for (;x;x-=x&-x) ret+=c[x]; return ret; }
	ll que(ll l,ll r) { return l<=r?que(r)-que(l-1):0; }
} T;
void dfs(ll p,ll f) {
	fa[p][0]=f,dep[p]=dep[f]+1,dfn[p]=++cnn,co[cnn]=p;
	for (ll i=1;i<K;i++) fa[p][i]=fa[fa[p][i-1]][i-1];
	for (ll i:e[p]) if (i!=f) dfs(i,p);
	dfm[p]=cnn;
}
ll lca(ll x,ll y) {
	if (dep[x]<dep[y]) swap(x,y);
	for (ll i=K-1;~i;i--) if (dep[x]-dep[y]>=1ll<<i) x=fa[x][i];
	if (x==y) return x;
	for (ll i=K-1;~i;i--) if (fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	return fa[x][0];
}
ll dis(ll x,ll y) { return dep[x]+dep[y]-dep[lca(x,y)]*2; }
ll fat(ll x,ll k) {
	while (k) x=fa[x][__lg(k&-k)],k^=k&-k;
	return x;
}
ll mdd(ll x,ll y) {
	if (dep[x]<dep[y]) swap(x,y);
	return fat(x,dis(x,y)/2);
}
void add(ll x,ll y) { e[x].pb(++cnn),e[cnn].pb(x),e[cnn].pb(y),e[y].pb(cnn); }
void dfs1(ll p,ll f,ll dis) {
	if (dis>dia&&p<=n) dia=dis,t=p;
	for (ll i:e[p]) if (i!=f) dfs1(i,p,dis+1);
}
void mian() {
	scanf("%lld%lld",&n,&q),cnn=n+q;
	for (ll i=1,x,y;i<n;i++) scanf("%lld%lld",&x,&y),add(x,y);
	for (ll i=1;i<=q;i++) scanf("%lld",&b[i]),add(b[i],n+i);
	cnn=0,dfs(1,0),dia=-1,dfs1(1,0,0),s=t,dia=-1,dfs1(s,0,0),md=mdd(s,t);
	for (ll i=1;i<=n;i++) T.add(dfn[i],1),ans+=dis(i,md);
	cout<<(ans+dia/2*n-dia)/2<<"\n";
	for (ll o=1;o<=q;o++) {
		n++,ans+=dis(n,md),T.add(dfn[n],1);
		pll nw=max(pll{dis(n,s),s},pll{dis(n,t),t}); ll nmd=md;
		if (nw.fi>dia) dia=nw.fi,s=nw.se,t=n,nmd=mdd(s,t);
		if (nmd!=md) {
			assert(fa[md][0]==nmd||fa[nmd][0]==md);
			if (fa[md][0]==nmd) {
				ll sw=T.que(dfn[md],dfm[md]);
				ans+=sw-(n-sw);
			}
			else {
				ll sw=T.que(dfn[nmd],dfm[nmd]);
				ans+=(n-sw)-sw;
			}
			md=nmd;
		}
		cout<<(ans+dia/2*n-dia)/2<<"\n";
	}
}
```

提供一个比较神金的实现。

朴素 $O(Tn^2)$ DP 是容易的。这个图没什么能用的性质，所以往直接优化这个暴力 DP 上想。

每轮转移方式已知且相同，每一步有若干格子不能走，求能走到哪些格子。看起来很状压啊。

就，这个时候可以把每行的 DP 数组 $f_{i,j}$ 压成一个数 $f_i$，转移的时候相当于不同行之间通过左移右移表示列的变化。每一步转移完把那些在不合法格子上的位跟预处理的 mask 与一下去掉。

但是我觉得把每一行都压一次有一些繁琐，考虑把整个矩阵压到一起。使用 bitset 压进整个矩阵（按遍历顺序重标号一遍这个矩阵然后拍到一维），理论上我们会得到一个 $n^2$ 的状压数组，然后在上面进行一些左移右移就可以实现走步操作。

不过压整个矩阵会出现的问题就是，如果你在矩阵的左右边缘，正常来说有一些操作是不合法的，会走到外面去，但是拍到一维做的话这会被判定成走到了矩阵的另一端。

我的解决方案是压位的时候在矩阵的左右虚空补一列格子，搞成一个 $n$ 行 $n+2$ 列的矩阵，这样不合法的操作都会移到后期补的这些格子，你求一个 bitset 记录一下原图有的格子是哪些，每次处理完一轮操作就把 DP 数组跟这个 bitset 与一下，非法操作就都不存在了。

八种方向相当于左移/右移 $n,n+4,2n+3,2n+5$ 位。

现在考虑怎么求每一轮能走的格子。设第 $i$ 轮能走的格子的 bitset 为 $t_i$。直接暴力对每个 $a_{i,j}$ 更新可能的 $t_i$ 显然会被一堆 $2$ 卡死，那么我们提前把所有 $a_{i,j}$ 相等的 $(i,j)$ 压到同一个 bitset 里再去用这个 bitset 统一更新 $t_{ka_{i,j}}$ 即可。

做完了吧。算一下空间，你发现 64MB 只能开下一半的 $T$ 个 $n^2$ 的 bitset。哇。

那好吧，目前的时间复杂度是一个类似 $O(\frac{Tn^2}{\omega})$ 的东西，看起来还有压榨空间。空间复杂度瓶颈是 $T$ 个 $t_i$，所以我们可以在 DP 的时候分两半做，每次预处理一半的 $t_i$。

不过预处理的部分也要用很多的 bitset，那么我们对于大于某个阈值 $B$ 的 $a_{i,j}$ 直接暴力更新，否则存进 bitset 里统一更新。$B$ 可以取 $1000$。

至此你可以以 63MB 的低劣空间通过此题。

```cpp
const ll J=1e18,N=37,K=970,T=1e6+7,TT=1e3;
ll n,t,sx,sy,a[N][N],c[N][N],cnn;
bitset<K> b[T/2],g[TT],tmp,msk;
void mian() {
	scanf("%lld%lld%lld%lld",&n,&t,&sx,&sy);
	for (ll i=1;i<=n;i++) for (ll j=0;j<=n+1;j++) {
		c[i][j]=++cnn;
		if (1<=j&&j<=n) msk.set(c[i][j]);
	}
	tmp.set(c[sx][sy]);
	for (ll i=1;i<=n;i++) for (ll j=1;j<=n;j++) scanf("%lld",&a[i][j]);
	ll t1=min(T/2-1,t),t2=max(t-T/2+1,0ll);
	for (ll i=1;i<=n;i++) for (ll j=1;j<=n;j++) if (a[i][j]<=t) {
		if (a[i][j]>=TT) { for (ll k=a[i][j];k<=t;k+=a[i][j]) if (k<T/2) b[k].set(c[i][j]); }
		else g[a[i][j]].set(c[i][j]);
	}
	for (ll i=1;i<TT;i++) for (ll k=i;k<=t;k+=i) if (k<T/2) b[k]|=g[i];
	for (ll i=1;i<=t1;i++) 
		tmp=((tmp<<n)|(tmp<<n+4)|(tmp<<n*2+3)|(tmp<<n*2+5)|(tmp>>n)|(tmp>>n+4)|(tmp>>n*2+3)|(tmp>>n*2+5))&b[i]&msk,
		b[i].reset();
	for (ll i=1;i<=n;i++) for (ll j=1;j<=n;j++) if (a[i][j]<=t) {
		if (a[i][j]>=TT) for (ll k=a[i][j];k<=t;k+=a[i][j]) if (k>=T/2) b[k-T/2+1].set(c[i][j]);
	}
	for (ll i=1;i<TT;i++) for (ll k=i;k<=t;k+=i) if (k>=T/2) b[k-T/2+1]|=g[i];
	for (ll i=1;i<=t2;i++)
		tmp=((tmp<<n)|(tmp<<n+4)|(tmp<<n*2+3)|(tmp<<n*2+5)|(tmp>>n)|(tmp>>n+4)|(tmp>>n*2+3)|(tmp>>n*2+5))&b[i]&msk;
	vector<pll> ans;
	for (ll i=1;i<=n;i++) for (ll j=1;j<=n;j++) if (tmp.test(c[i][j])) ans.pb({i,j});
	cout<<ans.size()<<"\n";
	for (pll i:ans) cout<<i.fi<<" "<<i.se<<"\n";
}
```

其实并没有变得好写。

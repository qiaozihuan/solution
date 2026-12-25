神奇题。首先题目说点集可被分成 $2n$ 个三元环，但是只要求找到 $n$ 个，说明大概不是什么正经题。

于是开始乱想，不难想到一个不保对的暴力：每次从图里选一个点，然后尝试找一个它参与构成的三元环，把这个三元环从图里丢掉，否则把这个点丢了。

考虑这个做法找出的三元环数的下界 $d$，可以知道它是 $\frac{2}{3}n$，因为原图的最优构造方式会得到 $2n$ 个环，而我们每次选取三元环的最极端的情况是，选的这三个点在最优解下所在的三元环互不相同，导致这一选损失了 $2$ 个环。

注意到，在 $n$ 比较大的时候，这个暴力跑不出 $n$ 个三元环的概率，**非常低**。因为 $n$ 大的时候有相当高的容错率使得我们只要选错次数不多到离谱，就不至于不合法。错误率大概是个几分之几的 $O(n)$ 次方左右的东西。

所以一个极容易实现的正解出现了：把暴力做法里的选点变成随机选点，反复跑暴力直到出现一组解，$n$ 小的情况足以在时限内被覆盖，$n$ 大的情况几次就够。

随便写就可以了，跑得飞快。

```cpp
mt19937_64 dnr(time(0));
ll rnd(ll l,ll r) { return dnr()%(r-l+1)+l; }
ll n,m,c[N*6],has[N*6][N*6];
vector<pair<ll,pll>> ans;
vector<ll> e[N*6];
bool solve() {
	ans.clear();
	for (ll i=1;i<=n*6;i++) c[i]=0;
	vector<ll> v;
	for (ll i=1;i<=n*6;i++) v.pb(i);
	while (v.size()) {
		ll p=rnd(0,(ll)v.size()-1),x=v[p],flg=0;
		for (ll y:e[x]) if (!c[y]) {
			for (ll z:e[y]) if (!c[z]&&z!=x) {
				if (has[x][z]) {
					ans.pb({x,{y,z}}),c[x]=c[y]=c[z]=1;
					v.erase(v.begin()+p),v.erase(lower_bound(v.begin(),v.end(),y)),
					v.erase(lower_bound(v.begin(),v.end(),z));
					flg=1; break;
				}
			}
			if (flg) break;
		}
		if (!flg) v.erase(v.begin()+p),c[x]=1;
	}
	if (ans.size()>=n) {
		for (ll i=0;i<n;i++) cout<<ans[i].fi<<" "<<ans[i].se.fi<<" "<<ans[i].se.se<<"\n";
		return 1;
	}
	return 0;
}
void mian() {
	scanf("%lld%lld",&n,&m);
	for (ll i=1;i<=n*6;i++) {
		e[i].clear();
		for (ll j=1;j<=n*6;j++) has[i][j]=0;
	}
	for (ll i=1,x,y;i<=m;i++) {
		scanf("%lld%lld",&x,&y);
		if (x!=y) e[x].pb(y),e[y].pb(x),has[x][y]=has[y][x]=1;
	}
	while (!solve());
}
```

当然如果你没有注意到这一步结论也可以做。以下主要是官解提到的过程。

考虑上面提到的极端情况（一个被暴力选取的三元环在最优解中占用了多个三元环里的点），实际上我们可以依次对选出的三元环检查一遍把它的三个点分别再尝试匹配会不会配出更多的三元环，直到得到 $n$ 个三元环。优秀地实现这个过程可以做到 $O(n^3)$，不过常数也许比较超人。

至于为什么这样调整一定能调出来一个 $\ge n$ 的解，考虑证明：因为没有找到 $n$ 个三元环，所以肯定有大于 $3n$ 个点处于闲置状态，它们无法自己组成三元环。而我们最多只能把图分成 $2n$ 个三元环，所以图上至少有 $n$ 个互不相交的三元环至少包含了 $2$ 个没有被暴力选到的点。那么在找到 $n$ 个三元环之前一定是还能继续调整的。

官解说有网络流做法。

感觉这种思维链比较长，转化比较多的题很容易卡。

先考虑 $q=1,l=1,r=n$ 怎么做。

在二进制意义下做最值，容易想到按位贪心。这里数不是全集，所以想到 trie 树。

我们考虑按位确定答案。在 trie 树上沿着当前答案的前缀移动，考虑下一步如何向下：

- 如果向下是零个儿子，显然返回作为答案。
- 如果向下是一个儿子，考虑我们只需将当前取到该前缀的 $x$ 下一位取反，就能构造得到下一位必然是 $1$。由于前面已经 $\min$ 掉了，这里也不得不作为 $\min$ 贡献出来，所以这一位在答案中必然是 $1$。
- 如果向下是两个儿子，考虑每个 $x$ 总要选出一边作为 $0$ 贡献成 $\min$。所以下一位上一定是 $0$，再往后部分的 $\max$ 就是递归下去两边子树的较大值（显然是一个独立的子问题）。

注意到这里存在递归返回的操作，我们反过来向上做。这样更好刻画，也更方便维护。设 $dp_i$ 表示 $i$ 子树内的答案，那么我们有：

- 零个儿子，直接返回 $0$。
- 一个儿子，$dp_i\gets dp_{son}+2^d$，$d$ 表示向下那条边对应的二进制位。
- 两个儿子，$dp_i\gets \max(dp_{lson},dp_{rson})$。

这样就能做到 $\mathcal O(nmq)$ 了，可以获得 $21$ 分。

trickily，考虑拆开这个 $\max$，我们变成所有叶子都允许往根贡献它到根的那条链，挑出其中最大的一个一定是答案。容易发现，一个叶子到根的链的贡献就是所有那些没有兄弟的点的深度的 $2$ 次幂之和。我们考虑“没有兄弟”这个限制怎么刻画，显然对于每个叶子 $i$，我们可以找出它祖先每个点 $j$ 的兄弟在 $i$ 之前的上一次出现位置 $l_{ij}$ 和在 $i$ 之后的下一次出现位置 $r_{ij}$，那么这个点 $j$ 没有兄弟当且仅当查询区间被 $(l_{ij},r_{ij})$ 包含。

然后考虑一个叶子的整个贡献方式。可以发现被包含是一个优美的结构，$\mathcal O(m)$ 个祖先产生的 $\mathcal O(m)$ 个区间至多只带来 $\mathcal O(m^2)$ 种被包含的不同状态。注意到这 $\mathcal O(m^2)$ 个状态由于包含关系所以具有不合法不优的性质，换句话说，我们可以直接把一个叶子的贡献方式拆成 $\mathcal O(m^2)$ 个区间，最后我们只需要查所有包含查询区间的区间中权值最大的就行了。

于是考虑我们现在的贡献形式形如一个二维偏序：

- $l_{ij}\le l\le r\le r_{ij}$，只有完全包含询问区间的区间才能对应贡献。
- $l\le i\le r$，只有这个区间里的叶子允许贡献。但事实证明，这是一个不必要的限制。回到原来的暴力向上 dp 的做法进行考虑，可以发现即便我们允许超出范围的“不存在”的叶子进行贡献也显然不会影响答案。到这里问题都是等价转化，所以没有问题。

如果不考虑第二类限制没用，会产生一个 4-sides 的二维最值，非常难做。

考虑现在是一个 2-sides 的二维最值，离线加线段树即可做到 $\mathcal O(q\log n+nm^2\log n)$，但是 $nm^2$ 明显太大了，这个东西过不了。然而我们的修改是前后缀取 $\max$，于是可以换成值域分块，做到 $\mathcal O(q\sqrt n+nm^2)$ 就可以过了。

没完。你发现这题卡空间，我们没有办法给 trie 的每个节点开一个 `vector` 然后二分。于是要想找出左右第一个兄弟节点（$l_{ij},r_{ij}$）只能在 trie 树上插两遍。

还是没完。你发现这题卡空间，我们没办法存下来所有 $\mathcal O(nm^2)$ 个区间。这就有点恶心人了。

考虑我们求出这 $\mathcal O(nm^2)$ 个区间 $[l,r]$ 的过程：本质上也是在求一个 $l_{ij}\le l\le r\le r_{ij}$ 的 $w_i$ 之和。所以我们实际上也用到了离线来解决问题。

那么现在我们考虑把两块缝合在一起。最初我们是对 $n$ 个叶子分别算出区间然后存下来，那我们现在把对 $n$ 个叶子算区间的过程摊到询问的扫描线里面同时做，尝试获得对应左端点的所有区间。这只需要一边扫描线，一边维护所有叶子上 $\mathcal O(m)$ 的信息就好了。

总复杂度 $\mathcal O(nm^2+q\sqrt n)$。

自认为我写得比较具象。

```cpp
const int M=N*50;
int n,q,m;
ll a[N];
int tot=1;
int ch[M][2];
int f[M];
int leaf[N];
void insert(int id,ll x){
	int rt=1;
	fr2(i,m-1,0){
		if(!ch[rt][(x>>i)&1]){
			tot++;
			ch[rt][(x>>i)&1]=tot;
			f[tot]=rt;
		}
		rt=ch[rt][(x>>i)&1];
	}
	leaf[id]=rt;
}
vector <pair<pii,ll>> con;
vector <int> pos[N];
ll val[N][105];
vector <pair<pii,ll>> ofl[N];
vector <pii> pl[N],ql[N];
int tag[N*50];
int lbro[N][51],rbro[N][51];
int B;
int bl[N];
ll w[N],blw[N];
ll ans[N*5];
void add(int p,ll x){
	w[p]=max(w[p],x);
	blw[bl[p]]=max(blw[bl[p]],x);
}
ll query(int p){
	ll ans=0;
	fr1(i,bl[p]+1,bl[n]) ans=max(ans,blw[i]);
	for(int j=p;bl[j]==bl[p];j++) ans=max(ans,w[j]);
	return ans;
}
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	read(n),read(q),read(m);
	fr1(i,1,n) read(a[i]),insert(i,a[i]);
	fr1(i,1,n){
		int x=f[leaf[i]];
		int s=leaf[i];
		int d=0;
		while(x){
			int op=(ch[x][0]==s);
			lbro[i][d]=tag[ch[x][op]];
			x=f[x];
			tag[s]=i;
			s=f[s];
			d++;
		}
	}
	fr1(i,0,tot) tag[i]=n+1;
	fr2(i,n,1){
		int x=f[leaf[i]];
		int s=leaf[i];
		int d=0;
		while(x){
			int op=(ch[x][0]==s);
			rbro[i][d]=tag[ch[x][op]];
			x=f[x];
			tag[s]=i;
			s=f[s];
			d++;
		}
	}
	fr1(i,1,n){
		int x=f[leaf[i]];
		int s=leaf[i];
		int d=0;
		con.clear();
		while(x){
			int op=(ch[x][0]==s);
			int r=rbro[i][d];
			int l=lbro[i][d];
			con.push_back({{l+1,r-1},(1ll<<d)});
			pos[i].pb(l+1),pos[i].pb(r-1);
			d++;
			x=f[x];
			s=f[s];
		}
		sort(pos[i].begin(),pos[i].end());
		pos[i].resize(unique(pos[i].begin(),pos[i].end())-pos[i].begin());
		fr1(j,0,(int)pos[i].size()-1) pl[pos[i][j]].push_back({i,j});
		for(auto j:con){
			int r=lower_bound(pos[i].begin(),pos[i].end(),j.fi.se)-pos[i].begin();
			ofl[j.fi.fi].push_back({{i,r},j.se});
		}
	}
	B=sqrt(n);
	fr1(i,1,n) bl[i]=(i-1)/B+1;
	fr1(i,1,q){
		int l,r;
		read(l),read(r);
		ql[l].push_back({r,i});
	}
	fr1(i,1,n){
		for(auto k:ofl[i]) val[k.fi.fi][k.fi.se]+=k.se;
		for(auto j:pl[i]){
			int id=j.fi,l=j.se;
			ll sum=0;
			fr2(k,(int)pos[id].size()-1,l){
				sum+=val[id][k];
				add(pos[id][k],sum);
			}
		} 
		for(auto j:ql[i]) ans[j.se]=query(j.fi);
	}
	fr1(i,1,q) cout<<ans[i]<<'\n';
	ET;
}
//ALL FOR Zhang Junhao.
```

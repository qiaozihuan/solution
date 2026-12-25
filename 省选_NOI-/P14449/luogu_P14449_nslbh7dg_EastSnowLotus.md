大家好，我很喜欢猜猜猜题，但是我的队友去玩崩铁了导致我催了他 45 分钟他才去写代码。

大力猜测合法条件为不存在一个点有 $3$ 个非叶子的邻居。

证明：如果不存在这样的点，不难发现直接 dfs 即可，因为这个时候怪兽没法偷偷在你 dfs 其他子树的时候从你身后溜走。如果存在这样的点，你只要进入任何一个子树他就有可能趁机跑到其他的子树，因此你没法把它封死。

于是直接双指针动态维护出所有极小区间，通过记录每个点有多少个邻居的度数 $>1$ 即可，因为每条边只会在两个端点进/出区间的时候被计算一次，所以复杂度 $O(n+q)$。

有人嫌这个题解太简陋，贴个某个玩崩铁的人写的代码。

```cpp
int n,wzq,wqq,deg[maxn],ban,cnt[maxn],f[maxn];
vector<int>g[maxn];
set<int>st[maxn];
void solve(){
	cin>>n>>wzq>>wqq;
	F(_,1,wzq){
		int u,v;cin>>u>>v,g[max(u,v)].push_back(min(u,v));
	}
	auto add=[&](int u){
		for(int v:st[u])if(++cnt[v]==3)++ban;
	};
	auto del=[&](int u){
		for(int v:st[u])if(--cnt[v]==2)--ban;
	};
	int l=1;
	F(r,1,n){
		for(int x:g[r])if(l<=x)st[r].insert(x),st[x].insert(r),++deg[r],++deg[x];
		for(int x:st[r])cnt[r]+=(deg[x]>2);
		ban+=(cnt[r]>2);
		if(deg[r]>1)add(r);
		for(int x:st[r])if(deg[x]==2)add(x);
		for(;ban;++l){
			ban-=(cnt[l]>2);
			for(int x:st[l])st[x].erase(l),--deg[x];
			if(deg[l]>1)del(l);
			for(int x:st[l])if(deg[x]==1)del(x);
		}
		f[r]=l;
	}
	F(_,1,wqq){
		int l,r;cin>>l>>r,cout<<(f[r]<=l?"YES\n":"NO\n");
	}
}
```

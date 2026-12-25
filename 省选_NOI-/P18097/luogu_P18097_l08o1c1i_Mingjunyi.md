首先是经典转化，因为异或序列相等的充要条件是异或差分序列相等。

所以我们考虑，把异或序列上区间 $(l,r)$ 反转操作转化成异或差分序列中 $l,r + 1$ 两个位置同时单点反转。

我们接下来考虑如何能让 $a$ 串变成 $b$ 串。

下面记 $a^{\prime},b^{\prime}$ 为 $a,b$ 串的异或差分序列。

如果两个 01 串的异或差分序列存在一个点 $k$，$a^{\prime}_k \not = b^{\prime}_k$，并且后面的反转操作不影响该位置 $k$，那么显然不可能，全输出 `0`。

然后，我们记录下所有反转操作涉及的位置，并记录这些位置是否需要反转。需要反转记为 $1$，否则为 $0$。

对于每一个反转区间 $(l,r)$，考虑图论建模，连一条 $l \leftrightarrow r + 1$ 的边，表示这两个点需要同时反转。

不难发现，$a$ 串能变成 $b$ 串的充要条件是在不涉及反转的位置全部相同下，剩余每个连通块中 $1$ 的个数都为偶数。

::::info[证明]
根据异或的自反性，$A \oplus A = 0$。

在任意连通块中，可以任意选出 $x \leadsto y$ 的路径，同时反转 $x,y$ 而不影响其他点的状态。

例如：$x \rightarrow a \rightarrow b \rightarrow y$ 的路径，我们可以同时反转 $(x,a)$，$(a,b)$，$(b,y)$，这样 $a,b$ 的状态没有改变，$x,y$ 被同时反转。

所以，我们每次可以消除连通块中两个需要反转的位置，也就是每次可以减去连通块中的两个 $1$。

最后，$a,b$ 串相同需要每个位置都相同，也就是说最后所有连通块的 $1$ 的个数都是 $0$，即最开始的所有连通块中 $1$ 的个数都为偶数。
::::

先不考虑禁用区间的答案，如果存在某个连通块中 $1$ 的个数为奇数，由于奇数 = 奇数 + 偶数，所以不可能从使 $a$ 变成 $b$ 串，全输出 `0`。

考虑禁用区间，禁用区间相当于删掉一条边，关键就在于边是否是图中的**桥**！如果删掉的边不是桥，所有点的连通性显然没有改变，答案和未禁用区间是一样的；如果删掉的是图中的桥，那么有两种情况：
1. 偶数 = 偶数 + 偶数，一个有偶数个 $1$ 的连通块被拆成两个有偶数个 $1$ 的连通块，这个时候肯定仍然合法。
2. 偶数 = 奇数 + 奇数，一个有偶数个 $1$ 的连通块被拆成两个有奇数个 $1$ 的连通块，这个时候答案就变得不合法了。

所以在禁用区间的时候，要判断对应的边是否为**桥**，且桥分开的两个连通块是否都只含偶数个 $1$。

时间复杂度：$O(\sum(n + m))$。

::::success[AC-code]
```cpp
#include<bits/stdc++.h>
using namespace std;
void solve() {
	int n,m;cin>>n>>m;
	string a,b;cin>>a>>b;
	vector<array<int,2> > r(m + 2);
	vector<bool> used(n + 2);
	vector<bool> v(n + 2);
	vector<int> s(n + 2),sz(n + 2);
	for(int i = 1;i<=n + 1;i++) s[i] = i;
	auto find = [&](auto self,int x) -> int{
		if(s[x] ^ x) s[x] = self(self,s[x]);
		return s[x];
	};
 	for(int i = 1;i<=m;i++) {
		int L,R;cin>>L>>R;
		r[i] = {L,R};
		used[L] = used[R + 1] = true;
	}
	int ra = 0,rb = 0;
	a.push_back('0');
	b.push_back('0');
	for(int i = 0;i<=n;i++) {
		if(i) ra = (a[i] - '0') ^ (a[i - 1] - '0'),rb = (b[i] - '0') ^ (b[i - 1] - '0');
		else ra = (a[i] - '0'),rb = (b[i] - '0');
		if(ra == rb) v[i + 1] = false;
		else {
			v[i + 1] = true;
			sz[i + 1] = 1;
			if(!used[i + 1]) {
				for(int i = 1;i<=m;i++) cout<<"0";
				cout<<'\n';
				return;
			}
		}
	}

	used.clear();used.resize(n + 2,false);
	for(int i = 1;i<=m;i++) {
		auto [L,R] = r[i];
		int fL = find(find,L),fR = find(find,R + 1);
		if(fL == fR) continue;
		s[fL] = fR;
		sz[fR] += sz[fL];
	}
	for(int i = 1;i<=n;i++) {
		int fi = find(find,i);
		if(used[fi]) continue;
		used[fi] = true;
		if(sz[fi] & 1) {
			for(int i = 1;i<=m;i++) cout<<"0";
			cout<<'\n';
			return;
		}
	}

	vector<vector<int> > g(n + 2);
	vector<int> dfn(n + 2),low(n + 2),st(n + 2),bel(n + 2),siz(n + 2),f(n + 2);
	int top = 0;
	for(int i = 1;i<=m;i++) {
		auto [L,R] = r[i];
		g[L].push_back(R + 1);
		g[R + 1].push_back(L);
	}
	int num = 0,cnt = 0;
	auto tarjan = [&](auto self,int x,int fa) -> void{
		dfn[x] = low[x] = ++num;
		st[++top] = x;
		for(int it : g[x]) {
			if(it == fa) continue;
			if(!dfn[it]) {
				self(self,it,x);
				low[x] = min(low[it],low[x]);
			}else low[x] = min(dfn[it],low[x]);
		}
		if(low[x] == dfn[x]) {
			++cnt;
			int t;
			do{
				t = st[top--];
				siz[cnt] += v[t];
				bel[t] = cnt;
			}while(x ^ t);
		}
	};
	for(int i = 1;i<=n + 1;i++) 
		if(!dfn[i]) 
			tarjan(tarjan,i,0);
	g.clear();g.resize(n + 2);
	for(int i = 1;i<=m;i++) {
		auto [L,R] = r[i];
		if(bel[L] == bel[R + 1]) continue;
		g[bel[L]].push_back(bel[R + 1]);
		g[bel[R + 1]].push_back(bel[L]);
		#ifdef debug
		cerr<<"! "<<bel[L]<<" "<<bel[R + 1]<<'\n';
		#endif 
	}
	used.clear();used.resize(n + 2);
	auto dfs = [&](auto self,int x,int fa) -> void{
		f[x] = siz[x]; 
		used[x] = true;
		for(int it : g[x]) {
			if(it == fa) continue;
			self(self,it,x);
			f[x] += f[it];
		}
	};
	for(int i = 1;i<=cnt;i++) {
		if(used[i]) continue;
		dfs(dfs,i,0);
	}
	for(int i = 1;i<=m;i++) {
		auto [L,R] = r[i];
		int bl = bel[L],br = bel[R + 1];
		if(bl == br) {
			cout<<"1";
			continue;
		}
		int gm = min(f[bl],f[br]);
		if(gm & 1) {
			cout<<"0";
			continue;
		}else cout<<"1";
	}
	cout<<'\n';
}


signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
 	int T;cin>>T;
	while(T--) solve();
	return 0;
}
```
::::

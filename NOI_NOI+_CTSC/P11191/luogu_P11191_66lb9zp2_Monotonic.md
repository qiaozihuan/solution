以下视 $n,m$ 等阶。

先考虑单次询问怎么做。

显然有一种暴力做法，我们记录一个 $flag$ 数组，表示这个点存在走到 $1$ 没有障碍的路径，初始只有跟 $1$ 相连的节点的值为 $1$，其他都是 $0$。

我们把所有边反向，每次对一个节点发布命令时，如果这个节点的 $flag$ 为 $1$，且该点的剧团还没上场，就扫描它的所有出边并把出边连接的点的 $flag$ 设置为 $1$，并更新答案。

这样我们就得到了一个 $O(q(k+n))$ 的做法。

当然这个做法不太好优化，因为每次询问的是 $a$ 的一个区间，我们考虑如何在 $a$ 上计算答案。

考虑特殊性质 B，它提示了我们一种离线扫描线的做法，于是我们考虑如何固定左端点求答案。

我们可以处理出一个数组 $pre$，$pre_i$ 表示 $a_i$ 可以对答案产生贡献的最大的左端点。

那么只要 $l\le pre_i$，$a_i$ 就能对答案产生贡献。

先考虑怎么求出 $pre$ 数组，一种朴素的做法是，还是将图反向，然后我们再记录一个 $lst$ 数组，令 $lst_i$ 表示当前如果对节点 $i$ 发出命令，它能产生贡献的最大左端点。然后从左到右扫 $a$ 数组，对于一号节点有连边出去的点，令 $pre_i=lst_{a_i}=i$，否则 $pre_i=lst_{a_i}$，每次将暴力 $a_i$ 连出去的点 $y$ 的 $lst_y$ 更新为 $\max(lst_y,pre_i)$。这个做法在每个点的度数都不是很大的时候跑得飞快，可以通过特殊性质 $D$。

由于可能出现度数很大的点，那么我们很容易想到对点的度数根号分治，我们设置一个闸值 $B = \sqrt{n}$，对于度数 $deg_i\le B$ 的点直接暴力扫描出边；对于 $deg_i>B$ 的点（以下称之为大点），由于它的数量不超过 $\frac{n}{B}=\sqrt{n}$ 个，我们在每次扫到 $pre_i$ 的时候再扫描跟 $a_i$ 有连边的大点更新 $pre_i$。具体的，我们预处理出每个点跟它连边的大点有哪些，并对每一个大点额外记录一个 $ti$ 数组，其中 $ti_x$ 表示最后一个 $a_y=x$ 的 $pre_y$ 的值，在初始化 $pre_i$ 的时候扫描跟 $a_i$ 有连边的大点并更新 $pre_i$ 即可。

于是我们在 $O(k\sqrt{n})$ 的时间处理出了 $pre$ 数组。

接下来，我们把询问离线并插到左端点，把 $i$ 插到 $pre_i$ 表示一次修改，从右往左扫描 $l$，就可以用树状数组维护答案了。这部分是 $O((q+k)\log k)$ 的。

于是我们在 $O(k\sqrt{n}+(q+k)\log k)$ 的时间内解决了这个题。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
using namespace std;
ll read(){
	ll X = 0,r = 1;
	char ch = getchar();
	while(!isdigit(ch) && ch != '-') ch = getchar();
	if(ch == '-') r = -1,ch = getchar();
	while(isdigit(ch)) X = X*10+ch-'0',ch = getchar();
	return X*r;
}
const int N = 2e5+10;
const int B = 700;
int n,m,k,Q,a[N];
vector<int> G[N],v[N],g[N];
vector<pii> q[N];
int lst[N],ti[N],pre[N];
bool flag1[N];
int t[N],ans[N],b[N];
void add(int x,int y){
	while(x <= k){
		t[x] += y;
		x += x&(-x);
	}
}
int ask(int x){
	int res = 0;
	while(x){
		res += t[x];
		x -= x&(-x);
	}
	return res;
}
int main(){
	// freopen("show.in","r",stdin);
	// freopen("show.out","w",stdout);
    int C = read();
	n = read(); m = read(); k = read(); Q = read();
	for(int i=1;i<=m;i++){
		int u = read(),v = read();
		G[v].push_back(u);
	}
	for(int i=1;i<=k;i++) a[i] = read();
	for(int i=1;i<=n;i++)
		if(G[i].size() > B)
			for(int y : G[i]) g[y].push_back(i);
	for(int y : G[1]) flag1[y] = true;
	for(int i=1;i<=k;i++){
		int p = lst[a[i]];
		for(int y : g[a[i]]) p = max(p,ti[y]);
		if(flag1[a[i]]) p = i;
		ti[a[i]] = pre[i] = lst[a[i]] = p;
		if(G[a[i]].size() <= B)
			for(int y : G[a[i]]) lst[y] = max(lst[y],p);
	}
	for(int i=k;i>=1;i--) v[pre[i]].push_back(i);
	for(int i=1;i<=Q;i++){
		int l = read(),r = read();
		q[l].push_back(mk(r,i));
	}
	for(int i=k;i;i--){
		for(int x : v[i]){
			if(b[a[x]]) add(b[a[x]],-1);
			add(x,1); b[a[x]] = x;
		}
		for(pii it : q[i]) ans[it.se] = ask(it.fi);
	}
	for(int i=1;i<=Q;i++) cout << n-1-ans[i] << "\n";
    return 0;
}

```

## 闲话

一个很猎奇的不同思路。

## 思路

首先我们将必须连的边连上，并判断是否存在点有多条出边或出边形成了环，这个可以用并查集维护，那么现在我们就只需要考虑 $m=0,k\not=0$ 的情况。

我们将禁止边分为单向禁止边与双向禁止边，考虑单向禁止边如何搞，我们枚举每个点出发的单向禁止边，如果这条边的两个点不在一个联通块内就**连反边**，通过这样我们就可以去掉单向禁止边的限制。

在进行完以上操作后我们就已经建出了一个森林，然后我们直接枚举两个森林的根，并尝试将这两个根合并，即让其中一个根向另一棵森林中的某个点连边，这个判断是可以做到 $O(\log n)$ 的，而找点连边以及枚举虽然看上去是 $O(n^2)$ 的，但理论上由于一次加边失败只会由至少一条双向删除边或者一次加边引起，因此均摊大概 $O(n+k)$ 的。

于是这道题就做完了，代码中为了偷懒使用了大量 map，时间复杂度 $O((n+m+k)\log n)$。

## Code

需要进行很多的特判，并且要时刻注意目前连了多少条边。

```cpp
#include <bits/stdc++.h>
#include <unistd.h>
#define pii pair<int,int>
#define fi first
#define se second
#define maxn 300005
using namespace std;
int n,m,k,x,y,num,fa[maxn],fa2[maxn],cnt,len;
vector<int> v[maxn],v2[maxn],v3[maxn];
bitset<maxn> vis;
map<pii,int> tmp1,mp,mp2;
vector<int> lst;
int find(int x){return (fa2[x] == x ? x : fa2[x] = find(fa2[x]));}
void merge(int x,int y){fa2[find(x)] = find(y);}
bool check(int x,int y){
	if (fa[x] || find(x) == find(y)) return 0;
	int t = mp2[{x,find(y)}];
	if (t < (int)v3[find(y)].size()){
		for (int k : v3[find(y)]){
			if (!mp.count({x,k})){
				fa[x] = k;
				return 1;
			}
		}
		assert(0);
	}else return 0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n >> m >> k;
	for (int i = 1;i <= n;i++) fa2[i] = i;
	for (int i = 1;i <= m;i++) cin >> x >> y,x++,y++,v[x].push_back(y);
	for (int i = 1;i <= k;i++){
		cin >> x >> y,x++,y++,v2[x].push_back(y);
		if (tmp1.count({y,x})) mp[{x,y}] = mp[{y,x}] = 1;
		tmp1[{x,y}] = 1;
	}
	for (int i = 1;i <= n;i++){//处理必须边
		if ((int)v[i].size() > 1) cout << "NO",exit(0);
		if (!v[i].empty()){
			if (find(i) == find(v[i].back())) cout << "NO",exit(0);
			else fa[i] = v[i].back(),merge(i,v[i].back()),cnt++,vis[fa[i]] = 1;
		}
	}
	if (cnt > n-1) cout << "NO",exit(0);
	if (cnt == n-1) goto goto1;
	for (int i = 1;i <= n;i++){//处理单向禁止边
		for (int j : v2[i]){
			if (mp.count({i,j}) || find(i) == find(j)) continue;
			if (!fa[j]) fa[j] = i,merge(i,j),cnt++;
			if (cnt == n-1) goto goto1;
		}
	}
	for (int i = 1;i <= n;i++) 
		if (!fa[i]) lst.push_back(i);
	for (int i = 1;i <= n;i++) v3[find(i)].push_back(i);
	for (auto i : mp) mp2[{i.fi.fi,find(i.fi.se)}]++;//预处理每个点到一颗树中的双向禁止边的个数
	len = lst.size();
	cerr << len << "\n";
	for (int i = 0;i < len;i++){
		for (int j = i+1;j < len;j++){
			int x = lst[i],y = lst[j];
			if (check(x,y)) cnt++,merge(x,y);//注意这里要判两边，不然可以被卡
			if (check(y,x)) cnt++,merge(x,y);
			if (cnt == n-1) goto goto1;
		}
	}
	cout << "NO",exit(0);
	goto1:;
	for (int i = 1;i <= n;i++) if (fa[i]) cout << i-1 << " " << fa[i]-1 << "\n"; 
	return 0;
}

```

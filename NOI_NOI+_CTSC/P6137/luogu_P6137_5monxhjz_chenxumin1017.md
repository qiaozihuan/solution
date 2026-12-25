好题，联考T4，写T3写太久了，最后都没时间看这个题了。

## 做法

将两点间的贡献拆为横向的贡献和纵向贡献分别计算再相加。

对于横向的贡献，我们发现这时纵向的移动是不重要的，所以我们将同一列上且相邻的点缩为一个点。
将可以直接到达的两个缩完的点连一条边，根据题目给出的性质，缩完之后的图是一棵树，我们直接对每一条边算贡献就可以了

纵向同理。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int n, x[N], y[N], fa[N], cnt[N], sum[N];
long long ans;
vector<int> v[N];
map<pair<int, int>, int> mp, mp2;
int Find(int x){
	return (!fa[x] ? x : fa[x] = Find(fa[x]));
}
void merge(int x, int y){
	int fx = Find(x), fy = Find(y);
	if(fx != fy)fa[fx] = fy;
}
void dfs(int x, int fa){
	sum[x] = cnt[x];
	for(int i : v[x]){
		if(i != fa){
			dfs(i, x);
			sum[x] += sum[i];
		}
	}
	ans += (n - sum[x]) * 1ll * sum[x];
}
void solve(){
	for(int i = 1; i <= n; i++){
		mp[{x[i], y[i]}] = i;
	}
	for(int i = 1; i <= n; i++){
		if(mp[{x[i], y[i] + 1}])merge(i, mp[{x[i], y[i] + 1}]);
	}
	for(int i = 1; i <= n; i++){
		if(mp[{x[i] - 1, y[i]}]){
			int xx = Find(i), x2 = Find(mp[{x[i] - 1, y[i]}]);
			if(!mp2[{xx, x2}])v[xx].push_back(x2), v[x2].push_back(xx);
			mp2[{xx, x2}] = mp2[{x2, xx}] = 1;
		}
		cnt[Find(i)]++;
	}
	dfs(Find(1), 0);
}
int main(){
	cin >> n;
	for(int i = 1; i <= n; i++){
		cin >> x[i] >> y[i];
	}
	solve(); //纵向
	mp.clear(), mp2.clear();
	for(int i = 1; i <= n; i++)fa[i] = cnt[i] = sum[i] = 0, v[i].clear();
	for(int i = 1; i <= n; i++)swap(x[i], y[i]);
	solve();//横向
	cout << ans % 1000000000 << '\n';
	return 0;
}
``````

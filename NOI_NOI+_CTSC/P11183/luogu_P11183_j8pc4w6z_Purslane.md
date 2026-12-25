# Solution

考虑题目中的颜色段组成的动态开点线段树。

如果我们覆盖了区间 $u$，就不可能覆盖他的任何一个父区间 $f$。因此我们相当于制定线段树上若干个节点进行颜色覆盖，每个点的颜色就是离他最近的覆盖的颜色。

很容易设计 $O(nkm)$ 的 DP：

设 $dp_{u,col}$ 为 $u$ 节点最近的颜色覆盖为 $col$，想要它的所有子节点都满足要求，它的儿子们最多还要进行多少次**额外的覆盖**。得到：

$$
dp_{u,col} = \min_{j} \{dp_{ls_u,j}+[col \neq j]\} + \min_{j} \{dp_{rs_u,j}+[col \neq j]\}
$$

特别的，当 $u$ 是叶子节点的时候，只有 $dp_{u,col_u}$ 不是 $+ \infty$；若 $col \neq 0$ 那么 $j$ 不能是 $0$。

考虑优化。显然 $col$ 必须在 $u$ 的子树中出现过，状态数直接转化为 $O(nk)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MAXM=3e6+10;
int k,n,m,rt,tot,c[MAXN],v[MAXN],flg[MAXM],ls[MAXM],rs[MAXM];
map<int,int> dp[MAXM];
vector<int> occ[MAXM];
#define mid (l+r>>1)
void update(int& k,int l,int r,int x,int y,int v) {
	if(!k) k=++tot;
	if(x<=l&&r<=y) return flg[k]=v,void();
	if(x<=mid) update(ls[k],l,mid,x,y,v);
	if(y>mid) update(rs[k],mid+1,r,x,y,v);
	return ;
}
void solve(int u) {
	occ[u].push_back(0);
	if(flg[u]) {
		occ[u].push_back(flg[u]);
		dp[u][flg[u]]=0;
		return ;
	}
	vector<pair<int,int>> ml,mr;
	solve(ls[u]),solve(rs[u]);
	for(auto pr:dp[ls[u]]) ml.push_back({pr.second,pr.first});
	for(auto pr:dp[rs[u]]) mr.push_back({pr.second,pr.first});
	for(auto id:occ[ls[u]]) occ[u].push_back(id);
	for(auto id:occ[rs[u]]) occ[u].push_back(id);
	sort(occ[u].begin(),occ[u].end()),occ[u].erase(unique(occ[u].begin(),occ[u].end()),occ[u].end());
	sort(ml.begin(),ml.end());
	sort(mr.begin(),mr.end());
	for(auto id:occ[u]) {
		int adl=INT_MAX,adr=INT_MAX;
		ffor(j,0,min((int)ml.size()-1,2)) {
			if(id&&!ml[j].second) continue ;
			adl=min(adl,ml[j].first+(ml[j].second!=id));
		}
		if(dp[ls[u]].count(id)) adl=min(adl,dp[ls[u]][id]);
		ffor(j,0,min((int)mr.size()-1,2)) {
			if(id&&!mr[j].second) continue ;
			adr=min(adr,mr[j].first+(mr[j].second!=id));
		}
		if(dp[rs[u]].count(id)) adr=min(adr,dp[rs[u]][id]);
		dp[u][id]=adl+adr;
	}
	dp[ls[u]].clear(),dp[rs[u]].clear(),occ[ls[u]].clear(),occ[rs[u]].clear();
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>k>>n>>m;
	ffor(i,1,n) cin>>c[i]>>v[i];
	int tmp=0;
	ffor(i,1,n) update(rt,0,(1<<k)-1,tmp,tmp+c[i]-1,v[i]),tmp+=c[i];
	solve(1);
	int mn=INT_MAX;
	for(auto pr:dp[1]) mn=min(mn,pr.second+!!pr.first);
	cout<<mn;
	return 0;
}
```

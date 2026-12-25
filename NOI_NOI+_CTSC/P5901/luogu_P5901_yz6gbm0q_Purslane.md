# Solution

直接考虑根号分治。

如果其中某个地区的人数超过了 $\sqrt n$ 就可以预处理。这样的地区的数量不超过 $\sqrt n$ 个。暴力计算他们做先辈和做后辈的答案。（用一个树上前缀和即可）

否则，这两个地区的总人数之和也不会超过 $2 \sqrt n$。考虑在每个祖先除计算答案，它想让对方的 DFS 序的值应当是在一个区间中。那么我们可以先预处理出每个地区的 DFS 序以及它对其他人要求（差分一下）排序后的结果。然后扫描线一下就可以了。

总复杂度为 $O(n \sqrt n)$（认为 $nq$ 同阶。）

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MAXK=400+10,MAXM=2.5e4+10;
int n,q,r,rt,tot,sze[MAXN],dfn[MAXN],pre[MAXN],esid[MAXN],bl=500;
vector<int> G[MAXN],pos[MAXM],dfn_st[MAXM];
vector<pair<int,int>> qr[MAXM];
ll ans1[MAXK][MAXM],ans2[MAXK][MAXM];
void dfs(int u) {
	dfn[u]=++tot,sze[u]=1;
	for(auto v:G[u]) dfs(v),sze[u]+=sze[v];
	return ;	
}
void add_pre1(int u) {
	for(auto v:G[u]) pre[v]+=pre[u],add_pre1(v);
	return ;
}
void add_pre2(int u) {
	for(auto v:G[u]) add_pre2(v),pre[u]+=pre[v];
	return ;	
}
void solve(int bl,int tot) { //1 bl 做祖先 
	ffor(i,1,n) pre[i]=0;
	for(auto id:pos[bl]) pre[id]=1;
	add_pre1(1);
	ffor(i,1,r) for(auto id:pos[i]) ans1[tot][i]+=pre[id];	
	ffor(i,1,n) pre[i]=0;
	for(auto id:pos[bl]) pre[id]=1;
	add_pre2(1);
	ffor(i,1,r) for(auto id:pos[i]) ans2[tot][i]+=pre[id];	
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>r>>q>>rt,pos[rt].push_back(1);
	ffor(i,2,n) {int bl,fa; cin>>fa>>bl,G[fa].push_back(i),pos[bl].push_back(i);}
	dfs(1),tot=0;
	ffor(i,1,r) for(auto id:pos[i]) dfn_st[i].push_back(dfn[id]),qr[i].push_back({dfn[id],1}),qr[i].push_back({dfn[id]+sze[id],-1});
	ffor(i,1,r) sort(dfn_st[i].begin(),dfn_st[i].end()),sort(qr[i].begin(),qr[i].end());
	ffor(i,1,r) if(pos[i].size()>bl) esid[i]=++tot,solve(i,tot);
	ffor(i,1,q) {
		int r1,r2;
		cin>>r1>>r2;
		if(pos[r1].size()>bl) cout<<ans1[esid[r1]][r2]<<endl;
		else if(pos[r2].size()>bl) cout<<ans2[esid[r2]][r1]<<endl;
		else {
			ll ans=0; int cnt=pos[r2].size(),tpos=0;
			for(auto pr:qr[r1]) {
				int id=pr.first,op=pr.second;
				while(tpos<dfn_st[r2].size()&&dfn_st[r2][tpos]<id) tpos++,cnt--;	
				ans+=op*cnt;
			}
			cout<<ans<<endl;
		}
	}
	return 0;
}

```

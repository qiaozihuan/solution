给一个不用可持久化 01 Trie 且离线的做法。

首先使用树链剖分，将对链的询问拆成 $\log n$ 个区间询问，于是这道题就变成给定区间求区间内某一个数与 $v$ 的最大异或和。

再考虑对每个询问的右端点 $r_i$ 排序，使用扫描线和 01 Trie，每次扫到 $i$ 将 $dfn$ 为 $i$ 的数插入 Trie 中，每次询问只需要在 Trie 中多判断一下当前节点对应的最大编号有没有大于等于 $l$ 即可。

时间复杂度 $O(n\log^2n)$，最慢点 137ms，成功抢到最优解。

```cpp
#include<bits/stdc++.h> 
using namespace std; 
int a[100010],b[100010],siz[100010],hev[100010],dep[100010],f[100010],top[100010],dfn[100010],ans[100010],t[3000010][2],mx[3000010],tim,cnt=1;
vector<int>v[100010];
struct ll{
	int l,r,x,id;
	bool operator<(const ll &a)const{
		return r<a.r;
	}
};
vector<ll>Q;
void insert(int x,int y){
	int pos=1;
	for(int i=29;i>=0;i--){
		int tmp=(x>>i)&1;
		if(!t[pos][tmp])t[pos][tmp]=++cnt;
		pos=t[pos][tmp],mx[pos]=y;
	}
	return;
}
int query(int x,int y){
	int pos=1,ans=0;
	for(int i=29;i>=0;i--){
		int tmp=(x>>i)&1;
		if(t[pos][tmp^1]&&mx[t[pos][tmp^1]]>=y)pos=t[pos][tmp^1],ans+=1<<i;
		else pos=t[pos][tmp];
	}
	return ans;
}
void dfs(int x,int fa){
	dep[x]=dep[fa]+1,siz[x]=1,f[x]=fa;
	for(int i:v[x]){
		if(i==fa)continue;
		dfs(i,x),siz[x]+=siz[i];
		if(siz[i]>siz[hev[x]])hev[x]=i;
	}
	return;
}
void dfs2(int x,int fa){
	dfn[x]=++tim,top[x]=(!top[x]?x:top[x]);
	if(hev[x])top[hev[x]]=top[x],dfs2(hev[x],x);
	for(int i:v[x]){
		if(i==fa||i==hev[x])continue;
		top[i]=i,dfs2(i,x);
	} 
	return;
}
void query_lca(int x,int y,int k,int id){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		Q.push_back({dfn[top[x]],dfn[x],k,id});
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	Q.push_back({dfn[x],dfn[y],k,id});
	return; 
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,q,p=0;
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs(1,0),dfs2(1,0);
	for(int i=1;i<=n;i++)b[dfn[i]]=a[i];
	for(int i=1;i<=q;i++){
		int op,x,y,k;
		cin>>op>>x>>y;
		if(op==1)Q.push_back({dfn[x],dfn[x]+siz[x]-1,y,i});
		else cin>>k,query_lca(x,y,k,i);
	}
	sort(Q.begin(),Q.end());
	for(ll i:Q){
		while(p<i.r)p++,insert(b[p],p);
		ans[i.id]=max(ans[i.id],query(i.x,i.l));
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n'; 
	return 0;
}
```

考虑定期重构。

我们假设每 $B_1$ 次操作进行一次重构。下文中“新加入的点”均指上次重构之后新加入的点。

我们对 dfn 序列分块，块内开一个 vector 从小到大存储块内的数，查询的时候遇到整块就在块的 vector 里二分，散块就暴力统计，然后遍历新加入的点，判断一下新加入的点是否是当前点的后代并统计答案。

设块长为 $B_2$，这样 $0$ 操作时间复杂度 $O(\frac{n\log n}{B_2}+B_2+B_1\log n)$，$1$ 操作时间复杂度 $O(B_2)$，$2$ 操作时间复杂度 $O(\log n)$。

重构时倍增数组不需要重新计算（因为 $2$ 操作中已经算过），考虑对所有点的权值做基数排序，再分别塞到对应的块的 vector 里，这样重构时间复杂度 $O(n+\sqrt V)$，总时间复杂度 $O(\frac{qn\log n}{B_2}+qB_2+\frac{q(n+\sqrt V)}{B_1}+qB_1\log n)$，取 $B_1=\sqrt{\frac{n+\sqrt V}{\log n}},B_2=\sqrt{n\log n}$ 最优，总时间复杂度 $O(q\sqrt{(n+\sqrt V)\log n})$，空间复杂度 $O(n\log n)$。不过实测取 $B_1=B_2=420$ 比较优。

注：进制不同，基数排序的时间复杂度会有差异。我在本题中写的基数排序时间复杂度是 $O(n+\sqrt V)$，即使用了 $\sqrt V$ 进制。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6e4+10,B=420;
vector<int> num[N/B+10];
vector<pair<int,int> > S1[50010],S2[50010];
int a[N],cnt;
vector<int> New;
int fa[N][18],dep[N],dfn[N],id,L[N],R[N],dfnn[N],b[N];
vector<int> v[N];
void dfs(int u,int f,bool flag){
	dep[u]=dep[f]+1;
	dfn[u]=++id;
	L[u]=R[u]=dfn[u];
	dfnn[dfn[u]]=u;
	if(flag){
		fa[u][0]=f;
		for(int i=1;i<=16;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
	}
	for(auto i:v[u])
		if(i!=f) dfs(i,u,flag),L[u]=min(L[u],L[i]),R[u]=max(R[u],R[i]);
}
int lca(int x,int y){
	if(x==y) return x;
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=16;i>=0;i--)
		if(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
	if(x==y) return x;
	for(int i=16;i>=0;i--)
		if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
	return fa[x][0];
}
int n,m;
int lastans,Tim,last;
int getid(int x){
	return (x-1)/B+1;
}
void Clear(bool flag){//重构
	id=0;
	dfs(1,0,flag);
	for(int i=0;i<=50000;i++) S1[i].clear(),S2[i].clear();
	for(int i=1;i<=n;i++) S1[a[i]%50000].emplace_back(a[i],dfn[i]);
	for(int i=0;i<=50000;i++)
		for(auto j:S1[i]) S2[j.first/50000].emplace_back(j);
	for(int i=1;i<=(n-1)/B+1;i++) num[i].clear();
	for(int i=0;i<=50000;i++)
		for(auto j:S2[i]) num[getid(j.second)].emplace_back(j.first);//以上部分是基数排序
	last=n;
	New.clear();
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		v[x].emplace_back(y),v[y].emplace_back(x);
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	cin>>m;
	Clear(1);
	while(m--){
		int opt,u,x;
		cin>>opt>>u>>x;
		u^=lastans,x^=lastans;
		Tim++;
		if(opt==0){
			lastans=0;
			if(u<=last){//如果不是新加入的点，那么它的子树里就一定有点不是新加入的，需要在已经分好块的序列中查询；如果是新加入的点，那么它的子树中的点也一定是新加入的
				if(getid(L[u])==getid(R[u]))
					for(int i=L[u];i<=R[u];i++) lastans+=(a[dfnn[i]]>x);
				else{
					for(int i=L[u];getid(i)==getid(L[u]);i++) lastans+=(a[dfnn[i]]>x);//散块
					for(int i=R[u];getid(i)==getid(R[u]);i--) lastans+=(a[dfnn[i]]>x);//散块
					for(int i=getid(L[u])+1;i<getid(R[u]);i++){
						int pos=upper_bound(num[i].begin(),num[i].end(),x)-num[i].begin();
						lastans+=num[i].size()-pos;
					}//整块块内二分
				}
			}
			for(auto i:New)//考虑新加入的点
				if(lca(i,u)==u) lastans+=(a[i]>x);
			cout<<lastans<<'\n';
		}
		if(opt==1){
			if(u<=last){//如果不是新加入的点，那么还要修改它在 vector 中的值
				int POS=getid(dfn[u]);
				for(int i=0;i<num[POS].size();i++){
					if(num[POS][i]==a[u]){
						num[POS][i]=x;
						break;
					}
				}
				for(int i=0;i<num[POS].size()-1;i++) if(num[POS][i+1]<num[POS][i]) swap(num[POS][i+1],num[POS][i]);
				for(int i=num[POS].size()-1;i;i--) if(num[POS][i-1]>num[POS][i]) swap(num[POS][i-1],num[POS][i]);
			}
			a[u]=x;
		}
		if(opt==2){
			++n;
			fa[n][0]=u;
			dep[n]=dep[u]+1;
			v[u].emplace_back(n),v[n].emplace_back(u);
			for(int i=1;i<=16;i++) fa[n][i]=fa[fa[n][i-1]][i-1];
			a[n]=x;
			New.emplace_back(n);
		}
		if(Tim%B==0) Clear(0);//定期重构
	}
}
```

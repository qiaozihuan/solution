我们称一个区间有贡献，当且仅当不存在一个更大的区间包含该区间，且这两个区间的 $\text{LCA}$ 相同。

一个有贡献的区间，要么是单独的一个点，要么是由两段连续且有贡献的区间合并来的。

因为区间只会合并 $n-1$ 次，所以有贡献的区间不超过 $2n$ 个。如果特判掉长度为 $1$ 的区间，那就降到 $n$ 以下了。

$\text{dfs}$ 记录每个区间左端点及右端点，通过启发式合并加并查集来维护，时间复杂度 $O(n\log n)$。（我用的是 $\text{map}$，多了个 $\log$，希望不要被卡）。

上述步骤也能使用笛卡尔树实现，可以看别的题解。

问题转化为有若干修改区间和查询区间，对于每一个查询区间，求与它的并集大小大于等于 $k_i$ 的修改区间中的最大值。

记修改区间为 $[L_i,R_i]$，查询区间为 $[l_i,r_i]$。

将修改区间对查询区间的贡献分为两类，一类为修改区间没有被查询区间包含，一类被包含。

对于前一类，等价于求出所有形如 $L_j\le l_i$ 的贡献，以及形如 $R_j\ge r_i$ 的贡献，后者可视为将前者翻转后重做一遍。

对于每个查询区间 $[l_i,r_i]$，所有 $L_j\le l_i \wedge R_j \ge l_i+k_i-1$ 的修改区间对其产生贡献。可以根据左端点排序，双指针加线段树即可。

对于后一类，对于每个查询区间 $[l_i,r_i]$，所有 $L_j\in [l_i,r_i-k_i+1] \ \wedge R_j-L_j+1\ge k_i$ 的修改区间对其产生贡献。可以根据修改区间长度以及 $k_i$ 排序，双指针加线段树亦可。总的时间复杂度 $O(n\log n)$。

> **update**: 其实第一类中 $R_j\ge r_i$ 在第二类中已经算过了，所以没必要再做一遍，可将分类改为修改区间的左端点是否被查询区间包含。

代码（基本还原的考场代码，时间复杂度 $O(n\log^2n)$，[民间数据评测记录](https://www.luogu.com.cn/record/192243538)）：

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define ll long long
#define cmax(a,b) a=max(a,b)
#define cmin(a,b) a=min(a,b)
#define rst(a,x) memset(a,x,sizeof(a))
#define ls p<<1
#define rs p<<1|1
#define lowbit(x) ((x)&-(x))
#define FAST ios::sync_with_stdio(false);cin.tie(nullptr);cout.tie(nullptr);
#define file(filename) FAST;freopen(filename ".in","r",stdin);freopen(filename ".out","w",stdout);
#define Test(filename,number) FAST;freopen(filename number ".in","r",stdin);freopen(filename ".out","w",stdout);

using namespace std;

const int N(5e5+5);

struct segment_tree{
	int t[N<<2];
	void build(int l,int r,int p){
		t[p]=0;
		if(l==r) return ;
		int mid=l+r>>1;
		build(l,mid,ls);build(mid+1,r,rs);
	}
	void update(int l,int r,int p,int x,int v){
		if(l==r) return cmax(t[p],v),void();
		int mid=l+r>>1;
		if(x<=mid) update(l,mid,ls,x,v);
		else update(mid+1,r,rs,x,v);
		t[p]=max(t[ls],t[rs]);
	}
	int query(int l,int r,int p,int L,int R){
		if(L<=l&&r<=R) return t[p];
		int mid=l+r>>1,res=0;
		if(L<=mid) res=query(l,mid,ls,L,R);
		if(R>mid) cmax(res,query(mid+1,r,rs,L,R));
		return res;
	}
}T;

int n,m,q,dep[N],ans[N];
struct node{
	int l,r,v,id;
}a[N<<1],b[N];
vector <int> G[N]; 
map <int,int> mp[N];

void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	a[++m]={u,u,dep[u],1};
	mp[u][u]=u;
	for(int v:G[u]){
		if(v==fa) continue;
		dfs(v,u);
		if(mp[v].size()>mp[u].size()) swap(mp[u],mp[v]);
		for(auto x:mp[v]){
			int l=x.first,r=x.second;bool flag=0;
			auto it=mp[u].upper_bound(r);
			if(it!=mp[u].end()&&it->first==r+1){
				r=it->second;
				mp[u].erase(it);
				flag=1;
			}
			it=mp[u].upper_bound(r);
			if(it!=mp[u].begin()){
				it--;
				if(it->second==l-1){
					l=it->first;
					mp[u].erase(it);
					flag=1;
				}
			}
			mp[u][l]=r;
			if(flag) a[++m]={l,r,dep[u],r-l+1};
		}
	}
}

void solve(){
	T.build(1,n,1);
	sort(a+1,a+m+1,[&](node x,node y){
		return x.l<y.l;	
	});
	sort(b+1,b+q+1,[&](node x,node y){
		return x.l<y.l;
	});
	for(int i=1,j=1;i<=q;i++){
		while(j<=m&&a[j].l<=b[i].l){
			T.update(1,n,1,a[j].r,a[j].v);
			j++;
		}
		cmax(ans[b[i].id],T.query(1,n,1,b[i].l+b[i].v-1,n));
	}
}

int main(){
	FAST
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs(1,0);
	cin>>q;
	for(int i=1;i<=q;i++){
		cin>>b[i].l>>b[i].r>>b[i].v;
		b[i].id=i;
	}
	sort(a+1,a+m+1,[&](node x,node y){
		return x.id>y.id;
	});
	sort(b+1,b+q+1,[&](node x,node y){
		return x.v>y.v;
	});
	for(int i=1,j=1;i<=q;i++){
		while(j<=m&&a[j].id>=b[i].v){
			T.update(1,n,1,a[j].l,a[j].v);
			j++;
		}
		ans[b[i].id]=T.query(1,n,1,b[i].l,b[i].r-b[i].v+1);
	}
	solve();
    //-----------------------------------------------------
	for(int i=1;i<=m;i++){
		swap(a[i].l,a[i].r);
		a[i].l=n-a[i].l+1,a[i].r=n-a[i].r+1;
	}
	for(int i=1;i<=q;i++){
		swap(b[i].l,b[i].r);
		b[i].l=n-b[i].l+1,b[i].r=n-b[i].r+1;
	} 
	solve();
    //----------------以上代码可以删除------------------------
	for(int i=1;i<=q;i++){
		cout<<ans[i]<<'\n';
	}
	return 0;
}

/*
things to check:
* Will it MLE?
* Is array big enough?
* Do you need long long?
* Is inf big enough?
* max or min?
* Yes,No or YES,NO?
* Is there anything extra to output?
* Did you Countershoot?
* Have you measured the limit data?
* More measurements should be cleared!!!
*/
```

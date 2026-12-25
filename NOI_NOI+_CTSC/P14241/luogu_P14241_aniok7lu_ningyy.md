## 题意
给出 $n$ 个开关，开关初始状态均为打开，有 $m$ 个区间，一个区间能被激活当且仅当区间内有且仅有一个开关是打开的，若一个编号为 $i$ 的区间激活，对答案的贡献为 $i^2$，这 $n$ 个开关会以一定顺序被关闭，求初始时的答案，以及每个开关关闭后的答案，强制在线。

## 思路
考虑线段树，一个区间在线段树上对应的节点个数为 $O(\log n)$ 级别的，这个区间被激活只有其对应的所有线段树节点和为 $0$ 才行。那我们可以考虑把线段挂到其相关的节点上，每次修改时若这个节点的权值小于 $1$，那么与其相关的线段激活状态都有可能发生改变，修改这些线段的贡献即可。

但直接暴力实现显然复杂度错误，会做许多无用的判断，我们考虑对每个线段开两个辅助数组 $vis$ 和 $cnt$。
分别表示一个线段的激活状态以及其对应的线段树节点中有多少权值大于 $0$。其中 $vis_i=0$ 表示这个线段没有激活过，$vis_i=1$ 表示这个线段处于激活状态，$vis_i=2$ 表示这个线段有激活过但现在不是激活状态。

显然一个线段 $i$ 的状态只有在 $vis_i\ne 2$ 并且 $cnt_i\le1$ 时才可能发生改变。判断只有满足条件的线段询问和修改贡献即可。

## 证明
为什么这样做复杂度就对了？

由于有 $vis,cnt$ 的限制，每个线段只有可能被询问两次状态，复杂度 $O(n\log n)$，而一个线段在线段树上的节点个数为 $O(n\log n)$ 级别的，所以枚举相关线段复杂度为 $O(n\log n)$，总复杂度也为 $O(n\log n)$，可以通过。

## 代码
注意多测清空以及开 `long long`。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
int n,m;
long long ans;
int t[N<<2];
int vis[N],cnt[N];
vector <int> v[N<<2];
struct node{
	int l,r;
}a[N];
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
void build(int p,int l,int r){
	v[p].clear();
	if(l==r) return t[p]=1,void();
	build(ls,l,mid);
	build(rs,mid+1,r);
	t[p]=t[ls]+t[rs];
}
int query(int p,int l,int r,int L,int R,int i,bool op){
	if(L>R || L>r || l>R) return 0;
	if(L<=l && r<=R){
		if(op) v[p].push_back(i),cnt[i]++;
		return t[p];
	}
	return query(ls,l,mid,L,R,i,op)+query(rs,mid+1,r,L,R,i,op);
}
void calc(int p){
	for(int i:v[p]){
		if(t[p]==0) cnt[i]--;
		if(vis[i]==2 || cnt[i]>1) continue;
		int x=query(1,1,n,a[i].l,a[i].r,i,0);
		if(x==1 && vis[i]==0) ans+=1ll*i*i,vis[i]=1;
		if(x==0 && vis[i]==1) ans-=1ll*i*i,vis[i]=2;
	}
}
void update(int p,int l,int r,int x){
	if(l==r) return t[p]=0,calc(p),void();
	if(x<=mid) update(ls,l,mid,x);
	else update(rs,mid+1,r,x);
	t[p]=t[ls]+t[rs];
	if(t[p]<=1) calc(p);
}
#undef ls
#undef rs
#undef mid
void solve(){
	ans=0;
	cin>>n>>m;
	build(1,1,n);
	for(int i=1;i<=m;i++){
		cin>>a[i].l>>a[i].r;
		++a[i].l,++a[i].r;
		vis[i]=cnt[i]=0;
		if(query(1,1,n,a[i].l,a[i].r,i,1)==1) ans+=1ll*i*i,vis[i]=1;
	}
	cout<<ans<<" ";
	for(int i=1,x;i<=n;i++){
		cin>>x;
		x=(x+ans)%n+1;
		update(1,1,n,x);
		cout<<ans<<" ";
	}
	cout<<"\n";
}
int T;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	for(cin>>T;T--;solve());
	return 0;
}

```

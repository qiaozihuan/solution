[$\text{Link}$](https://www.luogu.com.cn/problem/P10756)

首先考虑不带修怎么做。

考虑每个数带来的贡献，将贡献统计到左端点处，则是 $[\max (1,i-k+1),\min(i,n-k+1)]$ 这部分 $p$ 中的左端点与 $[\max (1,j-k+1),\min(j,n-k+1)]$ 这些 $q$ 中的左端点多一个重合，其中 $p_i=q_j$。

于是对于 $q=0$ 的情况，我们可以直接弄到线段树上扫描线解决。

现在思考交换相邻两个数会有什么变化，发现其实扫描线贡献区间的变化是 $O(1)$ 的。

于是考虑动态维护扫描线上每个位置的情况，直接去主席树上修改，然后把每个位置的极值和极值个数扔到线段树里去维护，复杂度 $O(n \log n)$，空间限制很松所以主席树随便过。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
bool Mst;
#define ll long long
#define pb emplace_back
#define pii  pair<int,int> 
const int N=1e5+10;
int n,k,qwq,tot,root[N],p[N],q[N],pos[N];
struct tree{
	int lson,rson,val,ma,cnt;
}t[351*N];
vector<pii>v[N];
inline void push_up(int u){
	t[u].ma=max(t[t[u].lson].ma,t[t[u].rson].ma);
	t[u].cnt=0;
	if(t[t[u].lson].ma==t[u].ma)t[u].cnt+=t[t[u].lson].cnt;
	if(t[t[u].rson].ma==t[u].ma)t[u].cnt+=t[t[u].rson].cnt;
	t[u].ma+=t[u].val;
}
inline void build(int &u,int l,int r){
	u=++tot;
	if(l==r){
	  t[u].cnt=1;
	  return;
	}
	int mid=(l+r)>>1;
	build(t[u].lson,l,mid);
	build(t[u].rson,mid+1,r);
	push_up(u);
}
inline void update(int &u,int l,int r,int ql,int qr,int val){
	t[tot+1]=t[u];
	u=++tot;
	if(ql<=l&&r<=qr){
	  t[u].val+=val;
	  t[u].ma+=val;
	  return;
	}
	int mid=(l+r)>>1;
	if(ql<=mid)update(t[u].lson,l,mid,ql,qr,val);
	if(qr>mid)update(t[u].rson,mid+1,r,ql,qr,val);
	push_up(u); 
}
struct sgt{
	int l,r;
	ll val;
	#define lson(u) (u<<1)
	#define rson(u) (u<<1|1)
}T[N<<2];
inline void build2(int u,int l,int r){
	T[u].l=l;
	T[u].r=r;
	if(l==r)return;
	int mid=(l+r)>>1;
	build2(lson(u),l,mid);
	build2(rson(u),mid+1,r);
}
inline void modify(int u,int x,int delta){
	if(T[u].l==T[u].r){
	  T[u].val+=delta;
	  return;
	}
	int mid=(T[u].l+T[u].r)>>1;
	if(x<=mid)modify(lson(u),x,delta);
	else modify(rson(u),x,delta);
	T[u].val=T[lson(u)].val+T[rson(u)].val;
}
inline void getans(int u){
	if(T[u].l==T[u].r){
	  cout<<T[u].l<<" "<<T[u].val<<"\n";
	  return;
	}
	if(T[rson(u)].val)getans(rson(u));
	else getans(lson(u));
}
bool Med;
signed main(){
	cin>>n>>k>>qwq;
	for(int i=1;i<=n;++i)cin>>p[i];
	for(int i=1;i<=n;++i)cin>>q[i],pos[q[i]]=i;
	for(int i=1;i<=n;++i){
	  v[max(1,i-k+1)].pb(max(1,pos[p[i]]-k+1),min(pos[p[i]],n-k+1));
	  v[min(i+1,n-k+2)].pb(-max(1,pos[p[i]]-k+1),-min(pos[p[i]],n-k+1));
	}
	build(root[0],1,n-k+1);
	for(int i=1;i<=n-k+1;++i){
	  root[i]=root[i-1];
	  for(pii p:v[i]){
		if(p.first>0)update(root[i],1,n-k+1,p.first,p.second,1);
		else update(root[i],1,n-k+1,-p.first,-p.second,-1);
	  }
	}
	build2(1,0,k);
	for(int i=1;i<=n-k+1;++i)
	  modify(1,t[root[i]].ma,t[root[i]].cnt);
	getans(1);
	int x;
	while(qwq--){
	  cin>>x;
	  if(k==1){
	  	cout<<"1 "<<n<<"\n";
		continue;
	  }
	  if(x>=k)modify(1,t[root[x-k+1]].ma,-t[root[x-k+1]].cnt);
	  modify(1,t[root[x+1]].ma,-t[root[x+1]].cnt);
	  modify(1,t[root[x]].ma,-t[root[x]].cnt);

	  if(x>=k)update(root[x-k+1],1,n-k+1,max(1,pos[p[x]]-k+1),min(pos[p[x]],n-k+1),-1);
	  if(x>=k)update(root[x-k+1],1,n-k+1,max(1,pos[p[x+1]]-k+1),min(pos[p[x+1]],n-k+1),1);

	  if(x+k<=n){
		update(root[x+1],1,n-k+1,max(1,pos[p[x+1]]-k+1),min(pos[p[x+1]],n-k+1),-1);
		update(root[x+1],1,n-k+1,max(1,pos[p[x]]-k+1),min(pos[p[x]],n-k+1),1);
	  }

	  if(x>=k)modify(1,t[root[x-k+1]].ma,t[root[x-k+1]].cnt);
	  modify(1,t[root[x+1]].ma,t[root[x+1]].cnt);
	  modify(1,t[root[x]].ma,t[root[x]].cnt);

	  swap(p[x],p[x+1]);

//	  for(int i=1;i<=n;++i)cout<<i<<" "<<t[root[i]].ma<<" "<<t[root[i]].cnt<<"\n";

	  getans(1);
	}
	cerr<<"\nTime: "<<clock()/1.0/CLOCKS_PER_SEC*1000.0<<" ms\n";
	cerr<<"Memory: "<<(&Mst-&Med)/1024.0/1024.0<<" MB\n";
	return 0;
}
```

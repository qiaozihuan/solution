设当前最大攻击力为 $mx$。

那么显然有所有满足 $b_j>mx$ 的 $j$ 都会存活。

考虑剩下 $b_j\le mx$ 的部分。

显然如果攻击力最大的那个人防御力更大，那么它就不在 $b_j\le mx$ 部分里了，因此此时 $b_j\le mx$ 部分可以全部不存活。

我们发现，最优情况下，这部分要么是全部不存活，要么是只存活一个。

考虑全部不存活的具体情形，我们发现会是形如这样：攻击力最大的 $A$ 先把一群人干掉，然后剩下的人会是 $A$ 被 $B$ 干掉，$B$ 被 $C$ 干掉，$C$ 被 $D$ 干掉，......，最后一个人被 $b_j>mx$ 的 $j$ 干掉。

考虑这样需要满足些什么，假设上述方案中的 $A,B,C,\dots$ 为 $p_1,p_2,\dots,p_k$，那么显然有 $\forall 1<i\le n,b_{p_i}\le a_{p_{i-1}}$，且  $b_{p_k}\le \max_{j,b_j> mx} a_j$。

可以直接维护了，我们把 $a_i,b_i$ 看做数轴上一条线段 $[a_i,b_i)$，如果两条线段在数轴上是连续的，说明前面的能干掉后面的，于是问题转化为求 $[\max_{j,b_j> mx} a_j,mx)$ 这一段是不是被全部覆盖，如果是，则说明 $b_j\le mx$ 的部分可以被全部干掉，否则说明 $b_j\le mx$ 部分无论如何都剩下一个。

那么接下来的问题就是动态判断一个区间是否被覆盖，这个东西直接离散化后线段树即可；类似地，$\max_{j,b_j> mx} a_j$ 也可以线段树，搭配一个 `multiset` 即可。

时间复杂度 $O((q+n)\log n)$，常数略大。

给一份代码：

```cpp
#include<bits/stdc++.h>
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e9
#define endl '\n'
#define mod 998244353
#define frein freopen("boxing.in","r",stdin);
#define freout freopen("boxing.out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=2e6+10;

int n,q,tmp[maxn],tot; pii a[maxn];

unordered_map<int,int> mp;

struct Query{int v,x,y;}Q[maxn];

multiset<int> s[maxn];

struct Segtree{
	struct Node{int L,R,mx,mxid,sum;}tr[maxn*4];
	void pushup(int u){
		tr[u].mx=max(tr[u*2].mx,tr[u*2+1].mx);
		if(tr[u*2].mx==tr[u].mx)tr[u].mxid=tr[u*2].mxid;
		else tr[u].mxid=tr[u*2+1].mxid;
		tr[u].sum=tr[u*2].sum+tr[u*2+1].sum;
	}
	void build(int u,int l,int r){
		tr[u].L=l,tr[u].R=r;
		if(l==r){tr[u].mx=*(s[l].rbegin()),tr[u].mxid=l,tr[u].sum=s[l].size()-1; return;}
		int mxd=(l+r)>>1;
		build(u*2,l,mxd),build(u*2+1,mxd+1,r);
		pushup(u);
	}
	void update(int u,int x){
		if(tr[u].L==tr[u].R){tr[u].mx=*(s[x].rbegin()),tr[u].sum=s[x].size()-1; return;}
		if(tr[u*2].R>=x)update(u*2,x);
		else update(u*2+1,x);
		pushup(u);
	}
	int query(int u,int x,int y){
		if(tr[u].L>y||tr[u].R<x)return -inf;
		if(tr[u].L>=x&&tr[u].R<=y)return tr[u].mx;
		return max(query(u*2,x,y),query(u*2+1,x,y));
	}
	int querysum(int u,int x,int y){
		if(tr[u].L>y||tr[u].R<x)return 0;
		if(tr[u].L>=x&&tr[u].R<=y)return tr[u].sum;
		return querysum(u*2,x,y)+querysum(u*2+1,x,y);
	}
}T;

struct Segtree1{
	struct Node{int L,R,mi,tag;}tr[maxn*4];
	void pushup(int u){tr[u].mi=min(tr[u*2].mi,tr[u*2+1].mi);}
	void build(int u,int l,int r){
		tr[u].L=l,tr[u].R=r;
		if(l==r)return;
		int mid=(l+r)>>1;
		build(u*2,l,mid),build(u*2+1,mid+1,r);
		pushup(u);
	}
	void putdown(int u){
		int &v=tr[u].tag;
		tr[u*2].mi+=v,tr[u*2+1].mi+=v;
		tr[u*2].tag+=v,tr[u*2+1].tag+=v,v=0;
	}
	void update(int u,int x,int y,int k){
		if(tr[u].L>y||tr[u].R<x)return;
		if(tr[u].L>=x&&tr[u].R<=y){tr[u].tag+=k,tr[u].mi+=k; return;}
		if(tr[u].tag)putdown(u);
		update(u*2,x,y,k),update(u*2+1,x,y,k);
		pushup(u);
	}
	int query(int u,int x,int y){
		if(tr[u].L>y||tr[u].R<x)return inf;
		if(tr[u].L>=x&&tr[u].R<=y)return tr[u].mi;
		if(tr[u].tag)putdown(u);
		return min(query(u*2,x,y),query(u*2+1,x,y));
	}
}Tr;

void LSH(){
	int now=0;
	sort(tmp+1,tmp+1+tot);
	for(int i=1;i<=tot;i++)if(tmp[i]!=tmp[i-1])mp[tmp[i]]=++now;
	for(int i=1;i<=n;i++)a[i].first=mp[a[i].first],a[i].second=mp[a[i].second];
	for(int i=1;i<=q;i++)Q[i].x=mp[Q[i].x],Q[i].y=mp[Q[i].y];
	tot=now;
}

int solve(){
	int mx=T.tr[1].mx,mf=T.tr[1].mxid,cnt=T.querysum(1,mx+1,tot),mxg=T.query(1,mx+1,tot);
	if(mf>mx)return max(cnt,1);
	if(Tr.query(1,mxg,mf)>0)return max(1,cnt);
	else return cnt+1;
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i].first>>a[i].second,tmp[++tot]=a[i].first,tmp[++tot]=a[i].second;
	for(int i=1;i<=q;i++)
		cin>>Q[i].v>>Q[i].x>>Q[i].y,tmp[++tot]=Q[i].x,tmp[++tot]=Q[i].y;
	LSH();
	for(int i=1;i<=tot;i++)s[i].insert(-inf);
	for(int i=1;i<=n;i++)s[a[i].second].insert(a[i].first);
	T.build(1,1,tot),Tr.build(1,1,tot);
	for(int i=1;i<=n;i++)Tr.update(1,a[i].second,a[i].first,1);
	cout<<solve()<<endl;
	for(int i=1;i<=q;i++){
		int v=Q[i].v,x=Q[i].x,y=Q[i].y;
		s[a[v].second].erase(s[a[v].second].find(a[v].first)); 
		T.update(1,a[v].second);
		Tr.update(1,a[v].second,a[v].first,-1);
		a[v]={x,y};
		s[y].insert(x);
		T.update(1,y);
		Tr.update(1,a[v].second,a[v].first,1);
		cout<<solve()<<endl;
	}
	return 0;
}
```

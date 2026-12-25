如果我们已知 $p$ 数组选的子区间，我们考虑对于每个 $q$ 中的 $i$ 求 $s_i=\sum_i^{i+k-1} f_i$，其中 $f_i$ 表示 $q_i$ 是否会产生贡献。

考虑用线段树求 $s_i$，我们依次加入选定的子区间，先预处理出 $w_i$ 表示 $q$ 中 $i$ 这个数的位置，然后每次区间修改即可。

如果 $q=0$，那么我们直接依次加入 $p_i$，如果 $i>k$ 了就再删除 $p_{i-k}$ ，就能做到单 $\log$。

再考虑 $q>0$ 的情况。因为求贡献时与顺序无关，我们发现 $swap(x,x+1)$ 时，注意到只有首项为 $x-k+1$ 和 $x+1$ 的子区间得到的线段树会受到影响。

我们发现每次得到的线段树都基于之前得到的，于是我们想到使用可持久化线段树做。

然后我们再新开一个线段树存 $p$ 每个子区间得到的贡献二元组。每次修改操作会先修改可持久化线段树，然后再把可持久化线段树得到的答案单点修改这个线段树。

首先，我可持久化线段树要区间操作，所以每次 $pushdown$ 前都要先新建节点（当然也可以标记永久化，但我赛事没想到，也懒得改了）。

其次，我的做法总共要修改 $2n+4m$ 次，每次修改新增 $4log$ 个节点，但我实测全开的话会 $TLE$ 所以必须把线段树的 $info$ 结构体拆开，减少空间常数。
# 代码
拆之前：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr int N=1e5+5,MX=400;
int tot,ls[N*MX],rs[N*MX];
struct info{
	int mx;
	ll cnt;
}s1[N<<2],s2[N*MX];
struct tag{
	int add;
}tg2[N*MX];
info merge(info x,info y){
	if(x.mx>y.mx) return x;
	if(x.mx<y.mx) return y;
	return {x.mx,x.cnt+y.cnt};
}
info apply(info x,tag y){
	return {x.mx+y.add,x.cnt};
}
tag composs(tag x,tag y){
	return {x.add+y.add};
}
void pushup1(int p){
	s1[p]=merge(s1[p<<1],s1[p<<1|1]);
}
void pushup2(int p){
	s2[p]=merge(s2[ls[p]],s2[rs[p]]);
}
void maketag2(int p,tag k){
	s2[p]=apply(s2[p],k);
	tg2[p]=composs(tg2[p],k);
}
void pushdown2(int p){
	if(tg2[p].add){
		maketag2(ls[p],tg2[p]);
		maketag2(rs[p],tg2[p]);
		tg2[p].add=0;
	}
}
int newnode(int p){
	int now=++tot;
	s2[now]=s2[p];
	tg2[now]=tg2[p];
	ls[now]=ls[p];
	rs[now]=rs[p];
	return now;
}
void build1(int p,int l,int r){
	if(l==r) return ;
	int mid=l+r>>1;
	build1(p<<1,l,mid);
	build1(p<<1|1,mid+1,r);
	pushup1(p);
}
int build2(int p,int l,int r){
	p=newnode(p);
	tg2[p].add=0;
	if(l==r){
		s2[p].cnt=1;
		s2[p].mx=0;
		return p;
	}
	int mid=l+r>>1;
	ls[p]=build2(ls[p],l,mid);
	rs[p]=build2(rs[p],mid+1,r);
	pushup2(p);
	return p;
}
void change1(int p,int l,int r,int x,info k){
	if(l==r){
		s1[p]=k;
		return ;
	}
	int mid=l+r>>1;
	if(x<=mid) change1(p<<1,l,mid,x,k);
	else change1(p<<1|1,mid+1,r,x,k);
	pushup1(p);
}
int change2(int p,int l,int r,int nl,int nr,tag k,bool vis){
	if(nl>nr) return p;
	if(!vis) p=newnode(p);
	if(nl<=l&&r<=nr){
		maketag2(p,k);
		return p;
	}
	int mid=l+r>>1,flag=0;
	if(tg2[p].add){
		ls[p]=newnode(ls[p]);
		rs[p]=newnode(rs[p]);
		pushdown2(p);flag=1;
	}
	if(nl<=mid) ls[p]=change2(ls[p],l,mid,nl,nr,k,flag);
	if(nr>mid) rs[p]=change2(rs[p],mid+1,r,nl,nr,k,flag);
	pushup2(p);return p;
}
info merge2(info x,info y){
	if(x.mx==y.mx) return {x.mx,x.cnt-y.cnt};
	return x;
}
int n,q,k,a[N],b[N],w[N],hd[N];
void get(int i){
	int l=max(1,w[a[i]]-k+1),r=min(n-k+1,w[a[i]]);
	hd[i]=change2(hd[i-1],1,n-k+1,l,r,{1},0);
	if(i>k){
		l=max(1,w[a[i-k]]-k+1),r=min(n-k+1,w[a[i-k]]);
		hd[i]=change2(hd[i],1,n-k+1,l,r,{-1},0);
	}
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>k>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i],w[b[i]]=i;
	build1(1,1,n-k+1);hd[0]=build2(0,1,n-k+1);
	for(int i=1;i<=n;i++){
		get(i);
		if(i>=k) change1(1,1,n-k+1,i-k+1,s2[hd[i]]);
	}
	cout<<s1[1].mx<<" "<<s1[1].cnt<<"\n";
	while(q--){
		int x;cin>>x;
		swap(a[x],a[x+1]);
		get(x);if(x+k<=n) get(x+k);
		if(x>=k) change1(1,1,n-k+1,x-k+1,s2[hd[x]]);
		if(x+k<=n) change1(1,1,n-k+1,x+1,s2[hd[x+k]]);
		cout<<s1[1].mx<<" "<<s1[1].cnt<<"\n";
	}
	return 0;
}
```
拆之后：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr int N=1e5+5,MX=425;
int tot,ls[N*MX],rs[N*MX];
int s1[N<<2],s2[N*MX];
ll s11[N<<2],s22[N*MX];
struct tag{
	int add;
}tg2[N*MX];
tag composs(tag x,tag y){
	return {x.add+y.add};
}
void pushup1(int p){
	if(s1[p<<1]>s1[p<<1|1]){
		s1[p]=s1[p<<1];
		s11[p]=s11[p<<1];
	}else if(s1[p<<1]<s1[p<<1|1]){
		s1[p]=s1[p<<1|1];
		s11[p]=s11[p<<1|1];
	}else{
		s1[p]=s1[p<<1];
		s11[p]=s11[p<<1]+s11[p<<1|1];
	}
}
void pushup2(int p){
	if(s2[ls[p]]>s2[rs[p]]){
		s2[p]=s2[ls[p]];
		s22[p]=s22[ls[p]];
	}else if(s2[ls[p]]<s2[rs[p]]){
		s2[p]=s2[rs[p]];
		s22[p]=s22[rs[p]];
	}else{
		s2[p]=s2[ls[p]];
		s22[p]=s22[ls[p]]+s22[rs[p]];
	}
}
void maketag2(int p,tag k){
	s2[p]+=k.add;
	tg2[p]=composs(tg2[p],k);
}
void pushdown2(int p){
	if(tg2[p].add){
		maketag2(ls[p],tg2[p]);
		maketag2(rs[p],tg2[p]);
		tg2[p].add=0;
	}
}
int newnode(int p){
	int now=++tot;
	s2[now]=s2[p];
	s22[now]=s22[p];
	tg2[now]=tg2[p];
	ls[now]=ls[p];
	rs[now]=rs[p];
	return now;
}
void build1(int p,int l,int r){
	if(l==r) return ;
	int mid=l+r>>1;
	build1(p<<1,l,mid);
	build1(p<<1|1,mid+1,r);
	pushup1(p);
}
int build2(int p,int l,int r){
	p=newnode(p);
	tg2[p].add=0;
	if(l==r){
		s2[p]=0;
		s22[p]=1;
		return p;
	}
	int mid=l+r>>1;
	ls[p]=build2(ls[p],l,mid);
	rs[p]=build2(rs[p],mid+1,r);
	pushup2(p);
	return p;
}
void change1(int p,int l,int r,int x,int xx1,int xx2){
	if(l==r){
		s1[p]=xx1;
		s11[p]=xx2;
		return ;
	}
	int mid=l+r>>1;
	if(x<=mid) change1(p<<1,l,mid,x,xx1,xx2);
	else change1(p<<1|1,mid+1,r,x,xx1,xx2);
	pushup1(p);
}
int change2(int p,int l,int r,int nl,int nr,tag k,bool vis){
	if(nl>nr) return p;
	if(!vis) p=newnode(p);
	if(nl<=l&&r<=nr){
		maketag2(p,k);
		return p;
	}
	int mid=l+r>>1,flag=0;
	if(tg2[p].add){
		ls[p]=newnode(ls[p]);
		rs[p]=newnode(rs[p]);
		pushdown2(p);flag=1;
	}
	if(nl<=mid) ls[p]=change2(ls[p],l,mid,nl,nr,k,flag);
	if(nr>mid) rs[p]=change2(rs[p],mid+1,r,nl,nr,k,flag);
	pushup2(p);return p;
}
int n,q,k,a[N],b[N],w[N],hd[N];
void get(int i){
	int l=max(1,w[a[i]]-k+1),r=min(n-k+1,w[a[i]]);
	hd[i]=change2(hd[i-1],1,n-k+1,l,r,{1},0);
	if(i>k){
		l=max(1,w[a[i-k]]-k+1),r=min(n-k+1,w[a[i-k]]);
		hd[i]=change2(hd[i],1,n-k+1,l,r,{-1},0);
	}
}
signed main(){
	freopen("demon.in","r",stdin);
	freopen("demon.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>k>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i],w[b[i]]=i;
	build1(1,1,n-k+1);hd[0]=build2(0,1,n-k+1);
	for(int i=1;i<=n;i++){
		get(i);
		if(i>=k) change1(1,1,n-k+1,i-k+1,s2[hd[i]],s22[hd[i]]);
	}
	cout<<s1[1]<<" "<<s11[1]<<"\n";
	while(q--){
		int x;cin>>x;
		swap(a[x],a[x+1]);
		get(x);if(x+k<=n) get(x+k);
		if(x>=k) change1(1,1,n-k+1,x-k+1,s2[hd[x]],s22[hd[x]]);
		if(x+k<=n) change1(1,1,n-k+1,x+1,s2[hd[x+k]],s22[hd[x+k]]);
		cout<<s1[1]<<" "<<s11[1]<<"\n";
	}
	return 0;
}
```

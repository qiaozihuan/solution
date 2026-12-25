考虑线段树。对于每一个区间，注意到只有 $O(k)$ 种包含数字本质不同的前缀/后缀。考虑维护他们的位置与包含数字。

合并的时候，如果一个区间本质不同前缀不满 $k$ 个，那么需要合并下一个序列的。每次加入的时候如果出现增加那么将位置记录下来即可。后缀同理。

同时，我们需要记录答案。考虑将左边后缀、右边前缀的首次出现位置留下来，做一个双指针合并时计算答案即可。

总复杂度 $O(nk\log n)$。

```cpp
#include <bits/stdc++.h>
#define double long double
#define lowbit(i) (i&(-i))
#define mid ((l+r)>>1)
using namespace std;
int n,k,q,a[100005];
struct node{
	pair<int,int> pre[51],suf[51];
	int ans;
	int lsiz,rsiz;
};
node merge(node x,node y){
	node z; z.ans=min(x.ans,y.ans);
	pair<int,int> a[105]; int tsiz=0;
	for(int i=x.rsiz;i>=1;i--) a[++tsiz]=x.suf[i];
	for(int i=1;i<=y.lsiz;i++) a[++tsiz]=y.pre[i];
	int tag[55]; for(int i=1;i<=k;i++) tag[i]=0;
	int r=0,tot=0;
	while(tot<k&&r<tsiz){
		r++;
		if(!tag[a[r].first]) tot++; tag[a[r].first]++;
	}
	if(tot==k) z.ans=min(z.ans,a[r].second-a[1].second+1);
	for(int l=1;l<tsiz;l++){
		if(tag[a[l].first]==1) tot--; tag[a[l].first]--;
		while(tot<k&&r<tsiz){
			r++;
			if(!tag[a[r].first]) tot++; tag[a[r].first]++;
		}
		if(tot==k) z.ans=min(z.ans,a[r].second-a[l+1].second+1);
	}
	for(int i=1;i<=k;i++) tag[i]=0;
	for(int i=1;i<=x.lsiz;i++) z.pre[i]=x.pre[i],tag[x.pre[i].first]=1; z.lsiz=x.lsiz;
	for(int i=1;i<=y.lsiz;i++) if(!tag[y.pre[i].first]) tag[y.pre[i].first]=1,z.pre[++z.lsiz]=y.pre[i];
	for(int i=1;i<=k;i++) tag[i]=0;
	for(int i=1;i<=y.rsiz;i++) z.suf[i]=y.suf[i],tag[y.suf[i].first]=1; z.rsiz=y.rsiz;
	for(int i=1;i<=x.rsiz;i++) if(!tag[x.suf[i].first]) tag[x.suf[i].first]=1,z.suf[++z.rsiz]=x.suf[i];
	return z;
}
struct sgt{
	node f[400005];
	void build(int i,int l,int r){
		if(l==r){
			f[i].lsiz=f[i].rsiz=1;
			f[i].pre[1]=f[i].suf[1]=make_pair(a[l],l);
			f[i].ans=1e9;
			if(k==1) f[i].ans=1;
			return ; 
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	void change(int i,int l,int r,int pos,int cg){
		if(l==r){
			f[i].lsiz=f[i].rsiz=1;
			f[i].pre[1]=f[i].suf[1]=make_pair(cg,l);
			f[i].ans=1e9;
			if(k==1) f[i].ans=1;
			return ; 
		}
		if(pos<=mid) change(i*2,l,mid,pos,cg);
		else change(i*2+1,mid+1,r,pos,cg);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
}tree;
signed main(){
	cin>>n>>k>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	tree.build(1,1,n);
	while(q--){
		int opt; cin>>opt;
		if(opt==1){
			int p,v; cin>>p>>v;
			tree.change(1,1,n,p,v);
		}
		else{
			if(tree.f[1].ans<=n) cout<<tree.f[1].ans<<"\n";
			else cout<<-1<<"\n";
		}
	}
	return 0;
}
```

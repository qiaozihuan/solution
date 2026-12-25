给一种极其简单的宝宝做法。

假设我们得到了 $[l,r]$ 的笛卡尔树，那么其中笛卡尔树左链和右链是永远不会被删除的，其余每个点都要等到左儿子和右儿子都被删掉才能被删，于是说他们的删除时间等于子树深度。

直接建出整个序列的笛卡尔树，令一个数作为最大值的区间为 $[l_i,r_i]$，假设询问区间为 $[lft,rit]$。当 $[l_i,r_i]$ 覆盖 $lft$ 或者 $rit$ 的时候，他会成为 $[lft,rit]$ 区间笛卡尔树的左链或者右链。那么只有当 $l_i>lft$ 并且 $r_i<rit$ 的时候可能被删除，再加上限制子树深度 $\le t$，就得到一个三维偏序形式，于是得到一个 $O(n\log^2 n)$ 做法。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int nn=2e5+5;
int n,st[nn],p[nn],ls[nn],rs[nn],q;
int l[nn],r[nn],f[nn],ans[nn];
struct node{
	int l,r,t,id;
};
node x[nn<<1],o[nn<<1];
int cnt;
void dfs(int x){
	if(ls[x]){
		l[ls[x]]=l[x],r[ls[x]]=x-1;
		dfs(ls[x]);
	}
	if(rs[x]){
		r[rs[x]]=r[x],l[rs[x]]=x+1;
		dfs(rs[x]);
	}
	f[x]=max(f[ls[x]],f[rs[x]])+1;
}
bool cmp(node l1,node l2){
	if(l1.l!=l2.l) return l1.l>l2.l;
	return l1.id<l2.id;
}
bool cmp2(node l1,node l2){
	if(l1.r!=l2.r) return l1.r<l2.r;
	return l1.id<l2.id;
}
struct BIT{
	int c[nn];
	inline int lb(int x){
		return x&(-x);
	}
	void add(int x,int z){
		for(int i=x;i<=n;i+=lb(i)){
			c[i]+=z;
		}
	}
	int query(int x){
		int res=0;
		for(int i=x;i>=1;i-=lb(i)) res+=c[i];
		return res;
	}
}tr;
void cdq(int l,int r){
	if(l==r) return ;
	int mid=(l+r)>>1;
	cdq(l,mid),cdq(mid+1,r);
	int sl=0;
	for(int i=l;i<=mid;i++){
		if(x[i].id==0){
			o[++sl]=x[i];
		}
	}
	for(int i=mid+1;i<=r;i++){
		if(x[i].id){
			o[++sl]=x[i];
		}
	}
	sort(o+1,o+sl+1,cmp2);
	for(int i=1;i<=sl;i++){
		if(o[i].id==0){
			tr.add(o[i].t,1);
		}
		else{
			ans[o[i].id]-=tr.query(o[i].t);
		}
	}
	for(int i=1;i<=sl;i++){
		if(o[i].id==0){
			tr.add(o[i].t,-1);
		}
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	int tp=0;
	for(int i=1;i<=n;i++){
		cin>>p[i];
		int k=tp;
		while(k&&p[st[k]]<p[i]) k--;
		if(k) rs[st[k]]=i;
		if(k<tp) ls[i]=st[k+1];
		st[++k]=i;
		tp=k; 
	}
	l[st[1]]=1,r[st[1]]=n;
	dfs(st[1]);
	for(int i=1;i<=n;i++){
		x[++cnt]={l[i],r[i],f[i],0};
	}
	for(int i=1;i<=q;i++){
		int lft,rit,t;
		cin>>lft>>rit>>t;
		ans[i]=rit-lft+1;
		lft++,rit--;
		x[++cnt]={lft,rit,t,i};
	}
	sort(x+1,x+cnt+1,cmp);
	cdq(1,cnt);
	for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
	return 0; 
} 
```

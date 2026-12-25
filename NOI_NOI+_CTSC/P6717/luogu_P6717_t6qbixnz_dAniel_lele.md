考虑转化，任意一个长度为 $k$ 的子区间的最大值与次大值之和等于距离不超过 $k$ 的两个数的和的最大值。

遇到这类每次修改一个位置查询的问题，容易想到线段树分治。对时间进行分治。将每个位置每个值在时间上对应的区间按线段树的方式剖成 $\log n$ 段。

想要线段树分治，就必须满足一个可无序添加的性质。对于这道题目，容易发现我们只需要在添加这个位置之前将答案与添加值和周围 $2k-1$ 个值的最大值之和取 $\max$ 即可。需要单点改区间最大值，使用一个线段树维护即可。总复杂度 $O((n+q)\log^2n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
struct sgt{
	int f[4000005];
	void change(int i,int l,int r,int pos,int cg){
		if(l==r){
			f[i]=cg;
			return ;
		}
		if(pos<=mid) change(i*2,l,mid,pos,cg);
		else change(i*2+1,mid+1,r,pos,cg);
		f[i]=max(f[i*2],f[i*2+1]);
	}
	int qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(ql>r||qr<l) return 0;
		return max(qry(i*2,l,mid,ql,qr),qry(i*2+1,mid+1,r,ql,qr));
	}
}tree;
vector<pair<int,int>> vc[400005];
void add(int i,int l,int r,int ql,int qr,int pos,int cg){
	if(ql<=l&&r<=qr){
		vc[i].push_back(make_pair(pos,cg));
		return ;
	}
	if(ql<=mid) add(i*2,l,mid,ql,qr,pos,cg);
	if(qr>mid) add(i*2+1,mid+1,r,ql,qr,pos,cg);
}
int lst[1000005],a[1000005],n,k;
void solve(int i,int l,int r,int maxv){
//	cout<<maxv<<"\n"; 
	for(auto v:vc[i]){
		int pos=v.first,cg=v.second;
		int L=max(1ll,pos-k+1),R=min(n,pos+k-1);
//		cout<<pos<<" "<<cg<<" "<<tree.qry(1,1,n,L,R)<<"\n";
		maxv=max(maxv,tree.qry(1,1,n,L,R)+cg);
		tree.change(1,1,n,pos,cg);
	}
//	cout<<i<<" "<<l<<" "<<r<<" "<<maxv<<"\n";
	if(l==r){
		cout<<maxv<<"\n";
		for(auto v:vc[i]){
			int pos=v.first,cg=v.second;
			tree.change(1,1,n,pos,0);
		}
		return ;
	}
	solve(i*2,l,mid,maxv);
	solve(i*2+1,mid+1,r,maxv);
	for(auto v:vc[i]){
		int pos=v.first,cg=v.second;
		tree.change(1,1,n,pos,0);
	}
}
signed main(){
	int q; cin>>n>>k>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=q;i++){
		int pos,cg; cin>>pos>>cg;
		add(1,0,q,lst[pos],i-1,pos,a[pos]);
		lst[pos]=i,a[pos]=cg;
	}
	for(int i=1;i<=n;i++) add(1,0,q,lst[i],q,i,a[i]);
	solve(1,0,q,0);
	return 0;
}
```

考虑从后往前维护以每个数为开头的最长上升和下降子序列的长度与数量。

对于每个位置，设它为中间的，于是找到的最长上升子序列应当放在右边，最长下降子序列应当放在左边，这样就可以得到长度与方案数。

记录 $\max$ 和 $ans$ 动态更新即可。最后输出的时候子序列外的都是可以随意放左/右，故答案为 $ans\times2^{n-\max}$。总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
vector<int> vc1,vc2;
struct node{
	int maxv,num;
};
node merge(node x,node y){
	node ans; ans.maxv=max(x.maxv,y.maxv),ans.num=0;
	if(x.maxv==max(x.maxv,y.maxv)) (ans.num+=x.num)%=mod;
	if(y.maxv==max(x.maxv,y.maxv)) (ans.num+=y.num)%=mod;
	return ans;
}
struct sgt{
	node f[1000005];
	void build(int i,int l,int r){
		if(l==r){
			f[i].maxv=f[i].num=0;
			return ;
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	void change(int i,int l,int r,int pos,node v){
		if(l==r){
			f[i]=merge(f[i],v);
			return ;
		}
		if(pos<=mid) change(i*2,l,mid,pos,v);
		else change(i*2+1,mid+1,r,pos,v);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	node qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(qr<=mid) return qry(i*2,l,mid,ql,qr);
		if(ql>mid) return qry(i*2+1,mid+1,r,ql,qr);
		return merge(qry(i*2,l,mid,ql,qr),qry(i*2+1,mid+1,r,ql,qr));
	}
}tree1,tree2;
signed main(){
	int n; cin>>n;
	int a[n+1],b[n+1]; for(int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
	sort(b+1,b+n+1); int m=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+m+1,a[i])-b;
	node bef,ans; bef.maxv=ans.maxv=ans.num=0,bef.num=1;
	tree1.build(1,0,m+1),tree2.build(1,0,m+1);
	tree1.change(1,0,m+1,m+1,bef);
	tree2.change(1,0,m+1,0,bef);
	for(int i=n;i>=1;i--){
		node p,p1=tree1.qry(1,0,m+1,a[i]+1,m+1),p2=tree2.qry(1,0,m+1,0,a[i]-1);
		p.maxv=p1.maxv+p2.maxv+1;
		p.num=p1.num*p2.num%mod;
		ans=merge(ans,p);
		p=tree1.qry(1,0,m+1,a[i]+1,m+1);
		p.maxv++;
		tree1.change(1,0,m+1,a[i],p);
		p=tree2.qry(1,0,m+1,0,a[i]-1);
		p.maxv++;
		tree2.change(1,0,m+1,a[i],p);
	}
	cout<<ans.maxv<<" "<<ans.num*qp(2,n-ans.maxv)%mod;
	return 0;
}

```

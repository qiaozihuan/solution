首先来整个贪心策略。首先我们需要前缀和大于等于 $0$，于是每次变成负的删一下前一个就行。然后我们要后缀和大于等于 $0$，对剩下来的从后往前扫一下做相同的事即可。

如果只需要前缀和大于等于 $0$，那么我们实际上只要求前缀和后求区间最小值，然后用结束位置的前缀和减去区间最小值即可。

我们考虑对后缀和干这件事，也就是前缀和我们维护的时候直接保证一下它大于等于 $0$，找出所有前缀和的最大值与 $[l,r]$ 的前缀和（在小于 $0$ 删除的情况下），便可统计答案。

考虑如何维护，通过手搓 $\text{start}\to\text{end}$，$\text{start}\to\text{maxv}$ 以及转移后可以发现这两个都是先平后斜率为 $1$ 的函数。线段树维护即可。总复杂度 $O((n+q)\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
struct line{
	int stv,cgp;
};
line composite(line x,line y){
	line ret;
	if(x.stv>y.cgp) ret={y.stv+(x.stv-y.cgp),x.cgp};
	else ret={y.stv,x.cgp+y.cgp-x.stv};
	return ret;
}
line chkmax(line x,line y){
	line ret;
	if(x.stv<y.stv) swap(x,y);
	ret.stv=x.stv;
	if(x.cgp-y.cgp+y.stv<=x.stv) ret.cgp=x.cgp;
	else ret.cgp=y.cgp+(x.stv-y.stv);
	return ret;
}
struct node{
	line out,maxv;
};
node merge(node x,node y){
	node z;
	z.out=composite(x.out,y.out);
	z.maxv=chkmax(x.maxv,composite(x.out,y.maxv));
	return z;
}
void debug(node x){
	cout<<"out "<<x.out.stv<<" "<<x.out.cgp<<"\n";
	cout<<"maxv "<<x.maxv.stv<<" "<<x.maxv.cgp<<"\n";
}
int a[500005],pre[500005];
struct sgt1{
	node f[2000005];
	void build(int i,int l,int r){
		if(l==r){
			if(a[l]==1) f[i].out={1,0},f[i].maxv={1,0};
			else f[i].out={0,1},f[i].maxv={0,1};
			return ;
		}
		build(i<<1,l,mid),build(i<<1|1,mid+1,r);
		f[i]=merge(f[i<<1],f[i<<1|1]);
	}
	void change(int i,int l,int r,int pos){
		if(l==r){
			if(a[l]==1) f[i].out={1,0},f[i].maxv={1,0};
			else f[i].out={0,1},f[i].maxv={0,1};
			return ;
		}
		if(pos<=mid) change(i<<1,l,mid,pos);
		else change(i<<1|1,mid+1,r,pos);
		f[i]=merge(f[i<<1],f[i<<1|1]);
	}
	node qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(qr<=mid) return qry(i<<1,l,mid,ql,qr);
		if(ql>mid) return qry(i<<1|1,mid+1,r,ql,qr);
		return merge(qry(i<<1,l,mid,ql,qr),qry(i<<1|1,mid+1,r,ql,qr));
	}
	void debug(int i,int l,int r){
		cout<<i<<" "<<l<<" "<<r<<"\n";
		::debug(f[i]);
		if(l==r) return ;
		debug(i<<1,l,mid),debug(i<<1|1,mid+1,r);
	}
}tree1;
struct sgt2{
	int f[2000005],lzt[2000005];
	void pushdown(int i){
		f[i<<1]+=lzt[i];
		f[i<<1|1]+=lzt[i];
		lzt[i<<1]+=lzt[i];
		lzt[i<<1|1]+=lzt[i];
		lzt[i]=0;
	}
	void build(int i,int l,int r){
		if(l==r){
			f[i]=pre[l];
			return ;
		}
		build(i<<1,l,mid),build(i<<1|1,mid+1,r);
		f[i]=min(f[i<<1],f[i<<1|1]);
	}
	void change(int i,int l,int r,int ql,int qr,int cg){
		if(ql<=l&&r<=qr){
			f[i]+=cg;
			lzt[i]+=cg;
			return ;
		}
		pushdown(i);
		if(ql<=mid) change(i<<1,l,mid,ql,qr,cg);
		if(qr>mid) change(i<<1|1,mid+1,r,ql,qr,cg);
		f[i]=min(f[i<<1],f[i<<1|1]);
	}
	int qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		pushdown(i);
		if(qr<=mid) return qry(i<<1,l,mid,ql,qr);
		if(ql>mid) return qry(i<<1|1,mid+1,r,ql,qr);
		return min(qry(i<<1,l,mid,ql,qr),qry(i<<1|1,mid+1,r,ql,qr));
	}
}tree2;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int n,q; cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i],pre[i]=pre[i-1]+a[i];
	tree1.build(1,1,n);
	tree2.build(1,0,n);
	while(q--){
		int opt; cin>>opt;
		if(opt==1){
			int x; cin>>x;
			a[x]=-a[x];
			tree1.change(1,1,n,x);
			tree2.change(1,0,n,x,n,a[x]<<1);
		}
		else{
			int l,r; cin>>l>>r;
			int ans=r-l+1;
			ans-=tree2.qry(1,0,n,l-1,l-1)-tree2.qry(1,0,n,l-1,r);
			auto tmp=tree1.qry(1,1,n,l,r); //debug(tmp);
			ans-=tmp.maxv.stv-tmp.out.stv;
			cout<<ans<<"\n";
		}
//		tree1.debug(1,1,n);
	}
	return 0;
}
```

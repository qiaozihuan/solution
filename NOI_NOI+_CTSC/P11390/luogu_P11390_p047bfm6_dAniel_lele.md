小清新题目。

首先考虑如下问题：

> 给定序列 $a$，求有多少子区间使得不存在出现次数在 $S$ 集合内的数字。

扫描线处理右端点在 $r$ 的情况。考虑添加一个 $a_i$ 对每个 $l$ 的合法性影响。首先原本前面第 $x+1$ 到 $x$ 个 $a_i$（$x\in S$）的 $l$ 对于 $a_i$ 变得合法，然后第 $x$ 到 $x-1$ 变得不合法。可以用线段树区间修改区间，不合法区间 $+1$，求区间最小值与对应数量，如果最小值为 $0$ 则把对应数量加入答案即可。总复杂度 $O(n|S|\log n+n\max_{x\in S}x)$。

现在要求每个数字都存在了，考虑容斥即可。总复杂度 $O(2^knk\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
int a[100005],vis[100005],lst[100005];
struct node{
	int cnt,maxv;
};
node merge(node x,node y){
	node z; z.cnt=0;
	z.maxv=max(x.maxv,y.maxv);
	z.cnt+=x.cnt*(x.maxv==z.maxv);
	z.cnt+=y.cnt*(y.maxv==z.maxv);
	return z;
}
struct sgt{
	node f[400005];
	int lzt[400005];
	void pushdown(int i){
		f[i*2].maxv+=lzt[i];
		lzt[i*2]+=lzt[i];
		f[i*2+1].maxv+=lzt[i];
		lzt[i*2+1]+=lzt[i];
		lzt[i]=0;
	}
	void build(int i,int l,int r){
		lzt[i]=0;
		if(l==r){
			f[i].cnt=1,f[i].maxv=0;
			return ;
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	void change(int i,int l,int r,int ql,int qr,int cg){
//		if(i==1) cout<<ql<<" "<<qr<<" "<<cg<<"\n";
		if(ql>qr) return ;
		if(ql<=l&&r<=qr){
			lzt[i]+=cg;
			f[i].maxv+=cg;
			return ;
		}
		pushdown(i);
		if(ql<=mid) change(i*2,l,mid,ql,qr,cg);
		if(qr>mid) change(i*2+1,mid+1,r,ql,qr,cg);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	node qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		pushdown(i);
		if(qr<=mid) return qry(i*2,l,mid,ql,qr);
		if(ql>mid) return qry(i*2+1,mid+1,r,ql,qr);
		return merge(qry(i*2,l,mid,ql,qr),qry(i*2+1,mid+1,r,ql,qr));
	}
	void debug(int i,int l,int r){
		cout<<i<<" "<<l<<" "<<r<<" "<<f[i].maxv<<" "<<f[i].cnt<<" "<<lzt[i]<<"\n";
		if(l==r) return ;
		debug(i*2,l,mid),debug(i*2+1,mid+1,r);
	}
}tree;
signed main(){
	int n,k; cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		lst[i]=vis[a[i]];
		vis[a[i]]=i;
	}
	int ans=0;
	for(int j=0;j<(1<<k);j++){
		tree.build(1,1,n);
		int tot=0;
		for(int i=1;i<=n;i++){
			int tmp=lst[i];
			for(int p=1;p<=k;p++){
				if((j>>(p-1))&1) tree.change(1,1,n,lst[tmp]+1,tmp,1);
				tmp=lst[tmp];
			}
			tmp=i;
			for(int p=1;p<=k;p++){
				if((j>>(p-1))&1) tree.change(1,1,n,lst[tmp]+1,tmp,-1);//cout<<lst[tmp]+1<<" "<<tmp<<" -1\n";
				tmp=lst[tmp];
			}
			auto add=tree.qry(1,1,n,1,i);
			tot+=(add.maxv==0)*add.cnt;
		}
		if(__builtin_popcount(j)&1) ans-=tot;
		else ans+=tot;
	}
	cout<<ans;
	return 0;
}
```

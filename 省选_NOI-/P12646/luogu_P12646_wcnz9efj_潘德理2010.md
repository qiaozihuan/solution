先把每个数取 $\log$，把乘 $2$ 变成加 $1$，下文中的描述也都在此意义下。

看到区间查询可以考虑使用线段树。

考虑线段树上每个节点需要维护什么东西，以及信息如何合并。

不难想到，每个节点至少需要存上：在对应区间的第一个数加 $k$ 后，**将整个区间变为升序的代价，以及变为升序后最后一个数的大小。其中 $K\in[0,32)$。预处理出这一部分**。

我们注意到，$a_i\le 10^9$，也就是说所有 $a_i$ 都小于 $2^{32}$。我们在上一步只存了 $K<32$ 的部分，$K\ge 32$ 的部分可以按以下方式计算出：

记这个区间为 $u$，左端点为 $le$，右端点为 $ri$，第 $i$ 个数的整数部分为 $k_i$，小数部分为 $p_i$。

加上 $K$ 后，第一个数的整数部分变为 $k_{le}+K$。其余所有数的整数部分都要至少先加到 $k_{le}+K$。由于这个数大于等于 $32$，所以每个原先的整数都小于这个值。不必担心加上负数的情况。这一部分的贡献为 $(k_{le}+K)(ri-le+1)-ksum_u$。（$ksum_u$ 为区间内所有数的 $k$ 的和）

整数部分已经加到相同了，但是小数部分仍有可能存在 $p_{i-1}>p_i$ 的情况。对于每一个出现这种情况的 $i\in [le+1,ri]$，都需要再给 $[i,ri]$ 中的每个数加 $1$。记在 $[le+1,ri]$ 这个区间内，这样的 $i$ 的数量为 $dc_u$，所有 $i$ 的下标之和为 $ds_u$，这一部分的贡献为 $dc_u(ri+1)-ds_u$。

**预处理出每个区间的 $ksum,dc,ds$**，可以在 $O(1)$ 时间计算。区间进行操作后，最后一个数的大小也可以计算出。

每个节点存储这些信息（前文中已用黑字标出）后，我们就可以合并两个区间的信息了。合并方式以及询问的处理应当是简单的，这里不再赘述。实在不知道怎么处理的话可以看下面代码。

时间复杂度 $O(n\log V)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define mid ((le+ri)>>1)
#define ls (u<<1)
#define rs ((u<<1)|1)
#define lp ls,le,mid
#define rp rs,mid+1,ri
#define int long long
using namespace std;
struct nd{
	int k;// 整数
	int p;// 小数，用整数表示 
};
nd tr(int x){
	nd res;
	res.k=log2(x);
	res.p=x;
	while(res.p<(1<<30)){
		res.p*=2;
	}
	return res;
}
nd add(nd x,int y){
	return {x.k+y,x.p};
}
bool operator<(nd x,nd y){
	return x.k<y.k||(x.k==y.k&&x.p<y.p);
}
bool operator<=(nd x,nd y){
	return x.k<y.k||(x.k==y.k&&x.p<=y.p);
}
bool operator>(nd x,nd y){
	return !(x<=y);
}
bool operator>=(nd x,nd y){
	return !(x<y);
}
int d(nd x,nd y){// get min p:y+p >= x
	if(y>=x) return 0;
	int d=x.k-y.k;
	if(x.p>y.p) d++;
	return d;
}
struct sgt{
	nd s[250010];
	int ks[1000010];//k sum
	int dc[1000010],ds[1000010];//d count/d sum
	int pc[1000010],ps[1000010];
	int ca[1000010][32];
	nd ed[1000010][32];
	void push_up(int u,int le,int ri){
		ks[u]=ks[ls]+ks[rs];
		dc[u]=dc[ls]+dc[rs]+pc[mid+1];
		ds[u]=ds[ls]+ds[rs]+ps[mid+1];
	}
	pair<int,nd> cas(int u,int le,int ri,int k){// s[le]+=k, minimum cost
		int kt=s[le].k+k;
		int len=ri-le+1;
		int w1=kt*len-ks[u];
		int w2=dc[u]*(ri+1)-ds[u];
		nd re={kt+dc[u],s[ri].p};
		return {w1+w2,re};
	}
	pair<int,nd> ret(pair<int,nd> r,int u,int le,int ri){
		int k=d(r.second,s[le]);
		if(k<32){
			return {r.first+ca[u][k],ed[u][k]};
		}
		else{
			pair<int,nd> tp=cas(u,le,ri,k);
			return {r.first+tp.first,tp.second};
		}
	}
	void build(int u,int le,int ri,int a[]){
		if(le==ri){
			s[le]=tr(a[le]);
			ks[u]=s[le].k;
			if(le>1&&s[le-1].p>s[le].p){
				pc[le]=1;
				ps[le]=le;
			}
			for(int j=0;j<32;j++){
				nd st=add(s[le],j);
				ca[u][j]=j;
				ed[u][j]=st;
			}
		}
		else{
			build(lp,a);
			build(rp,a);
			push_up(u,le,ri);
			for(int j=0;j<32;j++){
				tie(ca[u][j],ed[u][j])=ret({ca[ls][j],ed[ls][j]},rp);
			}
		}
	}
	void upd(int u,int le,int ri,int x,int y,pair<int,nd> &k){
		if(x<=le&&ri<=y){
			k=ret(k,u,le,ri);
			return;
		}
		if(x<=mid) upd(lp,x,y,k);
		if(y>mid) upd(rp,x,y,k);
	}
}t;
int n,q,a[250010];
signed main(){
/*	freopen("std.in","r",stdin);
	freopen("std.out","w",stdout);*/
	ios::sync_with_stdio(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	t.build(1,1,n,a);
	while(q--){
		int x,y;
		cin>>x>>y;
		pair<int,nd> res={0,{0,0}};
		t.upd(1,1,n,x,y,res);
		cout<<res.first<<"\n"; 
	}
}
```

:::

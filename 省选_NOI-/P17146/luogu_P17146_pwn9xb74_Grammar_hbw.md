[这题怎么和上周的题这么像呢？常常追忆过去导致的。](https://www.luogu.com.cn/article/pugx55j5)

先看对于一个询问来说怎么做。题目要求在所有数中选一些异或起来之后按位或上 $K$ 最大。显然 $K$ 中的位没有意义，我们把所有数先与上 $K$ 取反的值，然后就变成了直接求异或最大值。线性基板子。这个 fvv 没看到“按位”导致以为是最大值，吃了罚时 qwq。答案或上 $K$ 即可。上周是某些位一定没有，这次是某些位一定有。

考虑 $q$ 组询问。上线段树的话，由于线性基合并是双 $\log$ 的，那这个时候复杂度会来到惊人的 $O(n \log ^3 n)$。线性基的合并具有可重叠性，st 表可用。不过我用的是分治，每一层维护到 $mid$ 的后缀以及从 $mid+1$ 开始的前缀即可只合并一次，如果区间在同一边就递归下去。复杂度 $T(n)=T(\frac n 2)+O(n)$，也就是 $O(n \log n)$。对于每一个询问会做恰好一次线性基合并，所以总复杂度 $O(n \log n + q \log ^2 n)$。

:::info[Code Time]
```
#include <bits/stdc++.h>
using namespace std;
const int N=100007,B=30;
struct bs{
	int val[B];
	void clear(){
		for(int i=0;i<B;i++) val[i]=0;
	}
	void insert(int x){
		for(int i=B-1;~i;i--) if((x>>i)&1){
			if(val[i]) x^=val[i];
			else return void(val[i]=x);
		}
	}
	bs operator+(bs o){
		bs ans=*this;
		for(int i=B-1;~i;i--) if(o.val[i]) ans.insert(o.val[i]);
		return ans;
	}
	int query(){
		int ans=0;
		for(int i=B-1;~i;i--) ans=max(ans,ans^val[i]);
		return ans;
	}
} c[N];
int a[N],k;
struct query{int l,r,t;}; vector<query> hbw[N<<2];
#define ls(o) (o*2)
#define rs(o) (o*2+1)
int ans[N];
void solve(int l,int r,int o){
	if(l==r){
		for(auto i:hbw[o]) ans[i.t]=a[l];
		hbw[o].clear(); // hbw 提醒你：多测不清空，WA 见祖宗。
		return;
	}
	int mid=(l+r)>>1;
	vector<query> tmp;
	for(auto i:hbw[o]){
		if(i.r<=mid) hbw[ls(o)].push_back(i);
		else if(i.l>mid) hbw[rs(o)].push_back(i);
		else tmp.push_back(i);
	}
	hbw[o].clear();
	if(tmp.size()){
		for(int i=l;i<=r;i++) c[i].clear();
		c[mid].insert(a[mid]);
		for(int i=mid-1;i>=l;i--) {c[i]=c[i+1];c[i].insert(a[i]);}
		c[mid+1].insert(a[mid+1]);
		for(int i=mid+2;i<=r;i++) {c[i]=c[i-1];c[i].insert(a[i]);}
		for(auto i:tmp){
			bs qwq=c[i.l]+c[i.r];
			ans[i.t]=qwq.query();
		}
	}
	solve(l,mid,ls(o));
	solve(mid+1,r,rs(o));
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	int t;
	cin>>t;
	while(t-->0){
		int n,q;
		cin>>n>>q>>k;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<=n;i++) a[i]&=(~k);
		for(int i=1;i<=n*4;i++) hbw[i].clear();
		for(int i=1,l,r;i<=q;i++) cin>>l>>r,hbw[1].push_back({l,r,i});
		solve(1,n,1);
		for(int i=1;i<=q;i++) cout<<(ans[i]|k)<<'\n';
	}
	return 0;
}
```

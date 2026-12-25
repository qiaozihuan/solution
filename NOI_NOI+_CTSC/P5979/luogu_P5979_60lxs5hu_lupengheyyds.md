> CDQ 优化 DP
> 
> 使用场景：DP 转移不连续，考虑贡献。
> 
> 过程：利用分治，考虑 $[j,mid]\to [mid+1,r]$，即整体贡献。
> 
> 过程：$[l,mid],[l,mid]\to [mid+1,r],[mid+1,r]$ 重点在中间。

不难得到一个朴素的 DP 方程：$dp_i$ 表示以 $i$ 作为结尾划分的最大值为多少，有 $dp_i=1+\sum\limits_{j\le i\land i-j\in[mx_{j+1,i},mn_{j+1,i}]}dp_j$。其中$mn_{l,r}=\min_{i=l}^rd_i,mx_{l,r}=\max_{i=l}^rc_i$。DP 最值的方案数是套路的，这里的问题是， $j$ 的转移并**不连续**，无法通过往常的方法优化。

---

考虑每个 $j$ 对 $i$ 的贡献，记为 $j\to i$，那么可以使用 CDQ 将变为整体之间的贡献，加速计算。

考虑如何求出 $[l,mid]\to[mid+1,r]$。我们将 $mn_{j+1,i}$ 拆分为两块，即 $mn_{j+1,mid+1},mn_{mid+1,i},mx$ 同理，这样就变为了一个一元变量。那么条件变为：

- $mx_{j+1,mid+1}\le i-j\le mn_{j+1,mid+1}\implies i\in[mx_{j+1,mid+1}+j,mn_{j+1,mid+1}+j]$
- $mx_{mid+1,i}\le i-j\le mn_{mid+1,i}\implies j\in[i-mn_{mid+1,i},i-mx_{mid+1,i}]$

需要同时满足。

第二个条件直接线段树维护，第一个条件可以使用类似扫描线的方法解决，即动态加入删除。

于是做到了复杂度 $\mathcal O(n\log^2n)$。

## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> pa;
const int NN=1e6+5,INF=1e9,MOD=1e9+7;
int n,L[NN],R[NN];
struct DP{
	int f,g;
	DP(int _f=-INF,int _g=0){f=_f,g=_g;}
	DP operator+(DP b){
		if(f!=b.f)return (f>b.f)?*this:b;
		return DP(f,(g+b.g)%MOD);
	}
}dp[NN];
vector<pa> op[NN];
struct SegTr{
	DP sgt[NN<<2];
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	#define val(x) sgt[x]
	void Up(int p){
		val(p)=val(ls(p))+val(rs(p));
		return;
	}
	void Prune(int p,int pos,DP v,int L=1,int R=n){
		if(L==R){val(p)=v;return;}
		int mid=L+R>>1;
		if(pos<=mid)Prune(ls(p),pos,v,L,mid);
		else		Prune(rs(p),pos,v,mid+1,R);
		return Up(p);
	}
	DP Pick(int p,int l,int r,int L=1,int R=n){
		if(l>R||L>r||l>r)return DP();
		if(l<=L&&R<=r)return val(p);
		int mid=L+R>>1;
		return Pick(ls(p),l,r,L,mid)+Pick(rs(p),l,r,mid+1,R);
	}
}sgt;
void CDQ(int l,int r){
	if(l==r)return;
	int mid=l+r>>1;
	CDQ(l,mid);
	for(int i=mid,mx=L[mid+1],mn=R[mid+1];i>=l&&mx<=mn;i--){
		if(i+mx<=r&&i+mn>=mid+1){
			op[max(i+mx,mid+1)].push_back({i,1});
			op[min(i+mn,r)+1].push_back({i,-1});
		}
		mn=min(mn,R[i]);
		mx=max(mx,L[i]);
	}
	for(int i=mid+1,mx=0,mn=INF;i<=r;i++){//不能在mx>mn的时候break，因为还有余下的op操作，没有清空 
		for(pa opt:op[i]){
			int id=opt.first,si=opt.second;
			sgt.Prune(1,id,si==1?DP(dp[id].f+1,dp[id].g):DP());
		}
		op[i].clear();
		mx=max(mx,L[i]);
		mn=min(mn,R[i]);
		if(mx<=mn)dp[i]=dp[i]+sgt.Pick(1,max(i-mn,l),min(i-mx,mid));
	}
	for(pa opt:op[r+1])sgt.Prune(1,opt.first,DP());
	op[r+1].clear();
	CDQ(mid+1,r);
	return;
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>L[i]>>R[i];
	for(int i=1,mn=INF,mx=0;i<=n;i++){
		mx=max(mx,L[i]),mn=min(mn,R[i]);
		if(mx<=i&&i<=mn)dp[i]=DP(1,1);
	}
	CDQ(1,n);
	dp[n].f<=0?cout<<"NIE":cout<<dp[n].f<<" "<<dp[n].g<<"\n";
	return 0;
} 
```

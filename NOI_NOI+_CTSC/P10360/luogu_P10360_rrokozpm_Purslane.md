# Solution

这是很久之前 NOI 模拟赛的 T1，当时真的一点也不会啊。~~现在也一点都不会。~~

首先，注意到 $n$ 很小，按照 PA 名叫 Desant 的题的脾气肯定不是啥多项式复杂度，所以考虑直接搜。而且看到模 $2$，容易想到某些重复情况可以被抵消掉从而不产生贡献。

对于每个位置，只有 $1$（已经准备好）、$0$（还未准备好）、$-1$（未确定）。

如果两个位置 $a_i$ 和 $b_i$ 都是未确定，如果他们初始情况不同，最终的结果会相同也就是抵消掉了。因此只用考虑都是 $1$ 和都是 $0$ 的两种情况。

而如果都确定了，显然模拟即可。

如果只有一个确定，我们显然不能暴力枚举另一个得具体取值，这样就变成 $O(2^n)$ 的暴力了。发现这时候无论另一个数取 $0$ 还是 $1$，一定可以从交换或不交换中选一个（具体是什么取决于已确定的数的位置和值）。所以后继是固定的，可以直接交换或不交换。

等所有 $m$ 个决策都搜完了，可以做一遍 $O(n^2)$ 暴力判断哪些区间可能成为最终的连续段。

发现每做一次后继个数为 $2$ 的决策会使不确定的位置减少 $2$，因此复杂度为 $O(2^{\frac{n}{2}}(m+n^2))$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=40+5,MAXM=10000+10;
int n,m,a[MAXM],b[MAXM],op[MAXM],ans[MAXN];
void solve(void) {
	int cnt1=0,cnt0=0;
	ffor(i,1,n) if(op[i]==0) cnt0++;
	else if(op[i]==1) cnt1++;
	ffor(l,1,n) {
		int n0=0,n1=0;	
		ffor(r,l,n) {
			if(op[r]==0) n0++;
			else if(op[r]==1) n1++;
			if(!n1&&cnt0==n0) ans[r-l+1]^=1;	
		}
	}
	return ;
}
void dfs(int dep) {
	if(dep==m+1) return solve(),void();
	int oa=op[a[dep]],ob=op[b[dep]],i=dep;
	if(op[a[i]]==-1&&op[b[i]]==-1) {
		op[a[i]]=op[b[i]]=0;
		dfs(dep+1);
		op[a[i]]=op[b[i]]=1;
		dfs(dep+1);
		op[a[i]]=op[b[i]]=-1;
		return ;
	}
	if(op[a[i]]!=-1&&op[b[i]]!=-1) {
		if(op[a[i]]==1&&op[b[i]]==0) swap(op[a[i]],op[b[i]]);
		dfs(dep+1);
		op[a[i]]=oa,op[b[i]]=ob;
		return ;
	}
	if(op[a[i]]==-1) {
		if(ob==0) swap(op[a[i]],op[b[i]]);
		dfs(dep+1);
		if(ob==0) swap(op[a[i]],op[b[i]]);
	}
	else {
		if(oa==1) swap(op[a[i]],op[b[i]]);
		dfs(dep+1);
		if(oa==1) swap(op[a[i]],op[b[i]]);
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) cin>>a[i]>>b[i];
	ffor(i,1,n) op[i]=-1;
	dfs(1);
	ffor(i,1,n) cout<<ans[i]<<' ';
	return 0;
}
```

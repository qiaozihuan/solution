Update：原题解中部分讲解有误，不影响正解正确性，现已更正，感谢 @murder_drones 的指出。

首先转化成数 $A_{i,j}$ 的存活周期是 $[j,i]$，每个时刻只能选一个活着的数，问最大总值。

如果一个数 $A_{i,j}$ 没有被选上，且答案 $S$ 的子区间 $S[j:i]$ 中存在一个位置 $p$ 使得 $S_p<A_{i,j}$，那么显然可以把 $S_p$ 替换成 $A_{i,j}$。这告诉我们从大往小贪心选数是对的。

现在的问题是如何安排位置。令 $L_{A_i,j}=j,R_{A_{i,j}}=i$。加入某个 $v$ 时，先姑且尝试把 $v$ 插入在 $L_v$ 的位置。如果 $S_{L_v}$ 是空着的那么直接赢了。如果 $S_{L_v}$ 不是空着的，那么考虑从 $L_v$ 开始向后的整个非空连续段，现在需要向右扩展一格，可以从连续段中抽出几个位置接力，其中每个位置 $p_i$ 都满足 $R_{S_{p_i}}\geq p_{i+1}$，从而达到向后调整出一个空的目的，并且如果可以替换接力一定替换。同时，在插入之后可以用 $O(n)$ 的代价算出每个位置再一次成功插入所需最小的 $R$，从而 $O(1)$ 快速判断某个插入值是否合法。成功的插入只有 $O(n)$ 次，所以时间复杂度是 $O(n^2)$ 的。

正确性考虑如下证明。首先构造的答案合法性显然。现在考虑证明这样操作不会使得原来合法的答案变得不合法。在上述操作中，注意到如果 $i$ 被推到了 $t$ 处，那么 $[L_i,t)$ 处一定均有值，并且每个值的 $R$ 均不大于 $R_i$。假设有一个 $i$ 无法插入当前的答案集合，那么由上条性质可得当前 $L_i,R_i$ 所处的连续段 $[l,r]$ 处处都有值，若当前所有值（包括 $i$）均属于答案集合，那么 $|S'|=|[l,r]|+1\gt N(S')=|[l,r]|$。而之前已经证明大往小贪心选数是对的，所以由 Hall 定理可知矛盾，因此正确性得证。

```cpp
#include<bits/stdc++.h>

using namespace std;

using ll=long long;
const int N=2e3+9;

void solve(int n,vector<vector<int>> a,ll &ans,vector<int> &sol){
	int lim=n*(n+1)/2;
	vector<int> l(lim+1,0),r(lim+1,0);
	for(int i=0;i<n;i++){
		for(int j=0;j<=i;j++){
			l[a[i][j]]=j;
			r[a[i][j]]=i;
		}
	}

	ans=0;
	sol.resize(n,0);
	vector<int> req(n);
	iota(req.begin(),req.end(),0);
	for(int i=lim;i>=1;i--){
		if(r[i]>=req[l[i]]){
			ans+=i;
			int val=i,p=l[i];
			while(sol[p]){
				if(r[val]<r[sol[p]]) swap(val,sol[p]);
				p++;
			}
			sol[p]=val;
			for(int j=n-1;~j;j--){
				if(!sol[j]) req[j]=j;
				else{
					req[j]=j+1<n?req[j+1]:n;
					if(r[sol[j]]>=req[j]) req[j]=j;
				}
			}
		}
	}
}

signed main(){
	int n;
	cin>>n;
	vector<vector<int>> a(n);
	for(int i=0;i<n;i++){
		a[i].resize(i+1);
		for(int &x:a[i]) cin>>x;
	}
	
	ll ans=0;
	vector<int> sol;
	solve(n,a,ans,sol);

	cout<<ans<<endl;
	for(int i=0;i<n;i++) cout<<sol[i]<<' ';cout<<endl;

	return 0;
}
```

看到题解区好像没有简化 LARSCH 算法，来写一篇题解。

## 简化 LARSCH 算法

一种很好写的分治算法来解决转移的决策单调性问题。

设 $x$ 的最优决策点为 $opt_{x}$，$x$ 在区间 $[1,k]$ 里最优决策点为 $opt_{x,k}$。

### 决策单调性问题

对于 $i<j$，满足 $opt_i\le opt_j$ 的问题。

算法流程：

设现在在处理 $(l,r]$，$mid$ 为此区间的中点 $\lfloor \frac{l+r+1}{2}\rfloor$。

1. 遍历 $[opt_l,opt_{r,l}]$，以这些为决策点更新 $mid$。

2. 递归求解 $(l,mid]$。

3. 遍历 $(l,mid]$，以这些为决策点更新 $r$。

4. 递归求解 $(mid,r]$。

```cpp
inline void LARSCH(int l,int r){//处理 (l,r] 
	int mid=(l+r+1)/2;
	for(int j=opt[l];j<=opt[r];j++) if(w(j,mid)>dp[mid]) dp[mid]=w(j,mid);
	if(mid<r) LARSCH(l,mid);//注意是否进行递归的判断
	for(int j=l+1;j<=mid;j++) if(w(j,r)>dp[r]) dp[r]=w(j,r);
	if(l<mid) LARSCH(mid,r);//注意是否进行递归的判断
}
```

对整个区间进行递归前，我们还需要用 $w(1,i)$ 去更新一遍 $dp_i$。

这个算法时间复杂度是分治的 $O(n\log n)$。

正确性显然。

于是本题的 $w(j,i)=dp_{j-1}+|s_i-s_{j-1}-1-L|^P$。

可以证明这玩意满足四边形不等式。

使用 `long double` 套模板就行了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define double long double
int n,L,p,opt[100010],s[100010];
double dp[100010];
string t[100010];
inline double power(double x,long long y){
	if(x<0) return power(-x,y);
	if(!y) return 1ll;
	double tot=power(x,y>>1);
	if(y & 1) return tot*tot*x;
	else return tot*tot;
}
inline void LARSCH(int l,int r){//处理 (l,r] 
	int mid=(l+r+1)/2;
	for(int j=opt[l];j<=opt[r];j++) if(dp[j]+power(s[mid]-s[j]-1-L,p)<dp[mid])
		opt[mid]=j,dp[mid]=dp[j]+power(s[mid]-s[j]-1-L,p);
	if(mid<r) LARSCH(l,mid);
	for(int j=l;j<mid;j++) if(dp[j]+power(s[r]-s[j]-1-L,p)<dp[r])
		opt[r]=j,dp[r]=dp[j]+power(s[r]-s[j]-1-L,p);
	if(l<mid) LARSCH(mid,r);
}
vector<string>S; 
inline void solve(){
	cin>>n>>L>>p;
	for(int i=1;i<=n;i++) cin>>t[i],s[i]=s[i-1]+t[i].size()+1;
	for(int i=1;i<=n;i++) dp[i]=dp[0]+power(s[i]-1-L,p),opt[i]=0;
	LARSCH(1,n);
	if(dp[n]>1e18-1e-9) cout<<"Too hard to arrange\n";
	else{
		cout<<(long long)(dp[n])<<"\n";
		int T=n;
		S.clear();
		while(T){
			string u;
			for(int j=opt[T]+1;j<=T;j++) u+=t[j]+" ";
			u.pop_back();
			S.push_back(u),T=opt[T];
		}
		for(int i=S.size()-1;i>=0;i--) cout<<S[i]<<"\n";
	}
	cout<<"--------------------\n";
}
signed main() {
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```

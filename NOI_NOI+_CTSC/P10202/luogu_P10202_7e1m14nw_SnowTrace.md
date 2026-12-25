考前写题解加 RP。

赛中又想复杂了，明明是简单 dp 模板但是我又写了一个巨大抽象的区间 dp，甚至不能叫区间 dp，而且复杂度也非常抽象。

---

首先我们先看看性质 D 怎么做。

考虑枚举最后一次操作，枚举删的数是哪个以及删的数都是哪些位置的（注意，这些数在最初序列中的位置不一定是相邻的，因为可以通过删掉两个不相邻的数中间的所有数让它们最终变得相邻），然后考虑这些被删掉的数的位置之间的区间，它们显然是互不干扰的。

举个例子：

$n = 7$，最后一步我们删除的元素位置集合是 $\{3,5\}$，从而我们划分出三个互不干扰的区间 $[1,2],[4,4],[6,7]$ 从而可以递归下去求解，注意到互不干扰区间的操作可以穿插进行，比如我们先在第一个区间做一步删除，然后又去第二个区间做一步删除，然后又会到第一个区间做一步删除，这样是可行的，所以答案还要乘上一个组合数。

具体的设 $dp_{l,r,k}$ 表示考虑区间为 $[l,r]$，做了 $k$ 步操作把区间全消除完的情况数，随后枚举删完区间的最后一次操作，然后乘上一些子区间的权值即可。

期望得分 $40$。

---

枚举颜色这步显然必不可少。

我们考虑优化上面直接枚举删的数的位置是哪些的这个过程。

发现这个东西相当于对集合 $S = \{i | a_i = c\}$ 的所有非空子集计算答案并求和，我们考虑在每次转移时都做一次 $dp$ 以达到快速转移的目的。

具体的，设 $f_{i,j}$ 表示考虑到 $S$ 中第 $i$ 个元素，此时前面不属于 $S$ 的所有数全部被删空且 $S_i$ 不被删，做了 $j$ 次操作的方案数。

为了方便我们也钦定 $r+1$ 和 $l-1$ 都在 $S$ 里且这两个位置不会被删。

显然 $S_i$ 没被删那么这里的独立区间右端点是 $S_i-1$，然后我们枚举左端点（也就是枚举 $S_i$ 前面的第一个也没被删的元素，左端点位置应该是这个元素位置加上一），从而可以进行转移。

首先我们要枚举区间，然后要枚举最后一次操作删除的元素的颜色，然后枚举 $f_{i,j}$，然后枚举左端点，最后枚举当前的这个独立区间里面被删完用了多少次操作即可转移。

时间复杂度是 $O(n^6)$ 的，因为极小的常数所以跑的比较快。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1000000007;
int qp(int p,int q){
	int ans = 1,pro = p;
	while(q){
		if(q&1)ans = ans*pro%mod;
		pro = pro*pro%mod;q>>=1;
	}return ans;
}int jie[1005],inv[1005],C[1005][1005];
int CC(int n,int m){
	return jie[n]*inv[m]%mod*inv[n-m]%mod;
}int a[505];int n;int vis[55][55],dp[55][55][55];
void solve(int l,int r){//写了非常奇怪的形式的记忆化搜索，其实直接枚举区间也可以的。 
	if(l>r){
		dp[l][r][0] = 1;vis[l][r] = 1;return;
	}if(l == r){
		dp[l][r][1] = 1;vis[l][r] = 1;return;
	}for(int col = 1;col<=n;col++){//枚举最后一次删的数的颜色。 
		int ok = 0;for(int i = l;i<=r;i++)if(a[i] == col)ok = 1;
		if(!ok)continue;
		vector<int>pos;pos.push_back(114514);// pos 数组即为 S。 
		pos.push_back(l-1);for(int i = l;i<=r;i++)if(a[i] == col)pos.push_back(i);pos.push_back(r+1);
		//用dp辅助转移
		vector<vector<int> >ddp;
		ddp.resize(r-l+10);
		for(int i =0;i<=r-l+5;i++)ddp[i].resize(r-l+10,0);
		ddp[1][0] = 1;
		for(int i = 2;i<pos.size();i++){
			for(int j = 1+(i == (int)pos.size()-1);j<i;j++){// i+(i == pos.size()-1) 意味着右端点是 r+1 时，左端点不能是 l-1 
				if(!vis[pos[j]+1][pos[i]-1])solve(pos[j]+1,pos[i]-1);
				int len = pos[i]-pos[j]-1,len1 = pos[j]-l+1;
				for(int k1 = 0;k1<=len1;k1++){//枚举前面做了多少次操作 
					for(int k2 =0;k2<=len;k2++){//枚举当前段做了多少次操作 
						ddp[i][k1+k2] += ddp[j][k1]*dp[pos[j]+1][pos[i]-1][k2]%mod*C[k1+k2][k1]%mod;
						ddp[i][k1+k2]%=mod;
					}
				}
			}
		}for(int k = 0;k<=r-l+1;k++)dp[l][r][k+1] = (dp[l][r][k+1]+ddp[pos.size()-1][k])%mod; 
		//注意到我们算的是独立区间内所有需要的操作数的总和但是没有算上最后一次的操作，所以要加一 
	}
	vis[l][r] = 1;
}
signed main(){
	jie[0] = inv[0] = 1;
	for(int i = 1;i<=1000;i++)jie[i] = jie[i-1]*i%mod,inv[i] = qp(jie[i],mod-2);
	for(int i = 0;i<=1000;i++){
		for(int j =0;j<=i;j++)C[i][j] = CC(i,j);//预处理组合数 
	}cin >> n;for(int i = 1;i<=n;i++)cin >> a[i];
	solve(1,n);
	int ans =0 ;
	for(int i = 0;i<=n;i++)ans =(ans+dp[1][n][i])%mod;
	cout << ans << endl; 
	return 0;
}
```

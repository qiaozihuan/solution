题目大意：

> 给定 $n$ 个括号串，计算任意两个括号串 $s_i,s_j$ 拼接后本质不同子序列的个数。$i,j$ 可以相等。

题解中，把 `L` 和 `P` 看作括号串。

### 铺垫内容

如何计算一个串本质不同子序列的个数？我们希望让多个相同子序列只在一种情况中被计数，可以记录 $nxt_{i,0}$，$nxt_{i,1}$ 表示 $i$ 位置后面第一个 $0,1$ 的位置。显然对于任意子序列在这条 $nxt$ 链上只有一种路径，而且不同子序列对应不同路径。

接下来考虑对路径计数。$dp_{nxt_{i,0}} \larr dp_{nxt_{i,0}}+dp_{i}$，$dp_{nxt_{i,1}} \larr dp_{nxt_{i,1}}+dp_{i}$ 表示在当前路径后面加上 $0,1$。累加答案，就得到了本质不同子序列个数！

题目还有一个前缀 `(` 个数不小于 `)` 的限制，所以在 dp 上加一维表示个数差。那么 $dp_{i,j}$ 表示到第 $i$ 个位置结尾，个数差为 $j$ 的方案数。则答案为 $\sum\limits_{i=1}^{|S|}{dp_{i,0}}$，因为除去滚木串。暴力做法是 $O(n^2 |s|^2)$ 的。以下就是优化部分了。

### 正解

每次暴力拼接的过程中有大量的子序列在单独一个字符串中，但每次都被重新计算了，浪费了时间。那么是否可以保存单个字符串的子序列状态，然后考虑拼接产生的子序列呢？

怎么避免重复计数拼接的子序列？有一种方法是让子序列在 $s_i$ 中和尽量多位相同，剩下位再在 $s_j$ 中做类似匹配的东西。那么需要保证位于 $i$ 部分的子序列末尾不能在接上 $j$ 部分开头一位，若末尾位为 $j$，要求 $s_{i,[j+1,|s_i|]}$ 不出现开头位。所以需要计数 $s_i$ 中数量差为 $x$，开头位 $0,1$ 的子序列个数 $g_{i,x,0/1}$，以及 $s_i$ 中以 $j$ 位置结尾，个数差为 $-x$，后面有或无 $0,1$ 的子序列 $f_{i,x,j,1/0,1/0}$。两边不相同就可以匹配一对。$\sum\limits_{x=0}^{\min(|s_i|,|s_j|)}{\sum\limits_{k=1}^{|s_i|}{f_{i,x,k,0,0/1}\times g_{j,x,0}+f_{i,x,k,0/1,0}\times g_{j,x,1}}}$ 记为答案。

$g$ 因为统计的是开头位，所以倒着处理，同时括号需要翻转，这样处理出的个数差 $x$ 非负，只要和另一个串个数差相等就可以了。

可能还是不理解为什么不重？对每一个跨越两个串的子序列，左边贪心匹配，**必须匹配最多的位数**，且终点唯一，而右边反向贪心匹配。保证了子序列在左右两边的匹配路径唯一。所以乘法计数不会重复，显然遗漏也是不会的。

注意还有 $s_i$ 中已经匹配完毕，处理一个串中为空串的情况加进去就可以了，这里代码中是加入了 $f$ 的空串状态。

代码中变量和上文变量不全相同，$f \rarr g$，$g \rarr bk$，相信是好看懂的。

时间复杂度 $O(n |s|^2 + n^2 |s|)$，可以看到通过预处理来砍掉了回答答案时的一个 $|s|$。

### code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1205;
const int mod=1e9+7;
int n,len,dp[N][N],nxt[N][2],g[N][N][2][2],bk[N][N][2];
ll ans;
string s,str[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(NULL);cout.tie(NULL);
	//LL!
	cin>>n;
	for(int i=1;i<=n;i++) cin>>str[i];
	for(int i=1;i<=n;i++){
		s=" "+str[i];
		memset(dp,0,sizeof(dp));
		memset(nxt,0,sizeof(nxt));
		len=str[i].size();
		for(int j=len;j>=1;j--){
			nxt[j][0]=nxt[j+1][0];nxt[j][1]=nxt[j+1][1];
			if(s[j]=='L') nxt[j][0]=j;
			else nxt[j][1]=j;
		}
		dp[0][0]=1;
		for(int j=0;j<=len;j++){
			for(int k=0;k<=j;k++){
				if(nxt[j+1][0]) (dp[nxt[j+1][0]][k+1]+=dp[j][k])%=mod;
				if(nxt[j+1][1]&&k) (dp[nxt[j+1][1]][k-1]+=dp[j][k])%=mod;
			}
			for(int k=0;k<=j;k++)
				(g[i][k][nxt[j+1][0]>0][nxt[j+1][1]>0]+=dp[j][k])%=mod;
		}
		memset(dp,0,sizeof(dp));
		memset(nxt,0,sizeof(nxt));
		s=str[i]+" ";reverse(s.begin(),s.end());
		for(int j=len;j>=1;j--){
			nxt[j][0]=nxt[j+1][0];nxt[j][1]=nxt[j+1][1];
			if(s[j]=='P') nxt[j][0]=j;
			else nxt[j][1]=j;
		}
		dp[0][0]=1;
		for(int j=0;j<=len;j++){
			for(int k=0;k<=j;k++){
				if(nxt[j+1][0]) (dp[nxt[j+1][0]][k+1]+=dp[j][k])%=mod;
				if(nxt[j+1][1]&&k) (dp[nxt[j+1][1]][k-1]+=dp[j][k])%=mod;
			}
			if(j){
				for(int k=0;k<=j;k++)
					(bk[i][k][s[j]=='P']+=dp[j][k])%=mod;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			ans=bk[i][0][0];
			for(int k=0;k<=min(str[i].size(),str[j].size());k++){
				(ans+=1ll*g[i][k][0][0]*bk[j][k][1]+1ll*g[i][k][1][0]*bk[j][k][1])%=mod;
				(ans+=1ll*g[i][k][0][1]*bk[j][k][0]+1ll*g[i][k][0][0]*bk[j][k][0])%=mod;
			}
			cout<<ans<<" ";
		}
		cout<<"\n";
	}
	return 0;
}

```

# Solution

为什么题目限制是 $\sum |S_i| \le 4000$？我怎么没看见？？

----

看到字典序最小，考虑逐位判断。也就是说，我们需要知道当前一个前缀是否能够：在其后添加若干字符，使得整个字符串可以被划分为 $n$ 个子串，其中第 $i$ 个子串字典序不大于 $S_i$ 中某个长度和它相同的子串。

怎么办呢，可以设 $dp_{i,j,0/1}$ 表示，我们确定到答案第 $i$ 位，在 $S_1 + S_2 + \cdots + S_n$ 中匹配到了第 $j$ 个位置，选出的前缀是否已经严格小于答案的前缀了。

显然可以 $O(n + \sum |S_i|)$ 完成转移。而令 $m = \sum |S_i|$，则在 $(i,j,0/1)$ 的状态下，最多可以选出 $i+m-j$ 个数，最少是 $i+n-pos_j$（$pos_u$ 表示 $u$ 属于哪个字符串）。因此如果存在一个这样的 $(i,j,0/1)$（注意 $i$ 是定值，是我们正在决策的那一位），$k$ 在上述区间中，且 $dp_{i,j,0/1}=1$，那么就可以添加后缀。

所以你对这一位二分答案即可。复杂度 $O(mk \log |\Sigma|)$，其中 $\Sigma$ 表示字符集。

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=4000+10;
int n,k,tot,dp[MAXN][MAXN][2],sp[MAXN],ans[MAXN],tmp[MAXN][2];
string S[MAXN]; 
void solve(int u) {
	memset(dp[u],0,sizeof(dp[u])),memset(tmp,0,sizeof(tmp));
	ffor(i,1,n) ffor(j,sp[i],sp[i]+S[i].size()-1) tmp[i][0]|=dp[u-1][j][0],tmp[i][1]|=dp[u-1][j][1];
	if(dp[u-1][0][1]) tmp[0][1]=1;
	ffor(i,1,n) ffor(j,sp[i],sp[i]+S[i].size()-1) {
		int lim=1;
		if(S[i][j-sp[i]]-'a'>ans[u]) lim=0;
		ffor(o,0,lim) dp[u][j][o&(S[i][j-sp[i]]-'a'==ans[u])]|=tmp[i-1][o];
		if(j!=sp[i]) ffor(o,0,lim) dp[u][j][o&(S[i][j-sp[i]]-'a'==ans[u])]|=dp[u-1][j-1][o];
	}
	return ;
}
int bfind(int l,int r,int id) {
	int res=-1;
	while(l<=r) {
		int mid=(l+r>>1);
		ans[id]=mid,solve(id);
		int flg=0;
		ffor(i,1,n) ffor(j,sp[i],sp[i]+S[i].size()-1) {
			int lst=id+n-i,mx=id+tot-j;
			if(lst<=k&&k<=mx&&(dp[id][j][0]||dp[id][j][1])) flg=1;
		}
		if(flg) res=mid,r=mid-1;
		else l=mid+1;
	}
	return res;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	ffor(i,1,n) cin>>S[i],tot+=S[i].size();
	sp[1]=dp[0][0][1]=1;
	ffor(i,2,n) sp[i]=sp[i-1]+S[i-1].size();
	ffor(i,1,k) ans[i]=bfind(0,25,i),solve(i);
	ffor(i,1,k) cout<<(char)(ans[i]+'a');
	return 0;
}
```

### [P12550 [UOI 2025] Reversal ABC](https://www.luogu.com.cn/problem/P12550)

做法参考了 @ Shunpower 的这篇[题解](https://www.luogu.com.cn/article/gs54lren)。~~表述比较口语化，不太精简。~~

#### solution

结论：交换两个字母之后这两个字母不可能再反向交换回来。比如说交换了 AB，那么 A 只能跟后面的 B 再交换而不可能和前面的 C 交换。相当于把原序列分成很多段，每段里面只有两种字母，段内可以任意交换，而段与段之间不允许交换。

设 $cnt_{i,c}$ 为长度为 $i$ 的前缀中有多少个字符 $c$。

假设一段里面的字符是 AB，那么划分出这一段的贡献相当于在，这一段内每个 B 的前面有多少个 A（A 也必须在段内），即 $\sum_{i=l}^{r} [c_i=B](cnt_{i,A}-cnt_{l-1,A})$。于是进一步设 $sum_{i,B}$ 表示 $\sum_{j=1}^{i} [c_j=B]cnt_{j,A}$。那么一段的贡献就可以表示为：$sum_{r,B}-sum_{l-1,B}$。但是此时还多算了 B 在 $[l,r]$ 内但 A 在 $[1,l)$ 的贡献。减去即可（$cnt_{l-1,A}\times (cnt_{r,B}-cnt_{l-1,B})$）。

$cnt,sum$ 都可以 $O(n)$ 预处理求出，于是转移就是 $O(1)$ 的。

直接做是 $O(n^2)$ 的。

继续结论（感性证明）：

1. 一定不会有一段相同的字符划分到两段中。比如说这段字符是 B，那么往前划分就是与 A 交换，这段中一个 B 的贡献就相当于前面 A 的个数；同理往后划分这段中一个 B 的贡献就相当于后面 C 的个数。那么把当前段所有 B 往个数更多的方向交换一定更优的。
2. 划分出相邻两段的字符集中的一个完全包含另一个时，一定是不优的。把这两段合并起来贡献不会减少。

有了这两个结论之后可行的转移点个数就变成 $O(1)$ 的了。

考虑对于一个 $i$，$j$ 为最小可以使得 $(j,i]$ 中的字符种类不超过两种的位置。那么 $j+1$ 一定是一段相同字符的开头。设 $k$ 为这段相同字符的结尾。**此时对于 $i$ 有效的转移点只有 $j,k$。** 转移点不可能在 $j$ 之前；转移点在 $j$ 之后，$k$ 之前就把 $(j,k]$ 划分成了两段；转移点在 $k$ 之后，$(j,k+?]$ 中至少有两种字符，而这两种一定会包含当前段的所有字符。

双指针维护 $j$，暴力枚举这两种情况即可。最终做到复杂度 $O(n)$。

#### code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
inline void chkx(ll &x,ll y){x=max(x,y);}
const int maxn=1000004;
int T_,n;char ch;
int a[maxn];
int cnt[maxn][3];ll sum[maxn][3];
inline bool chk(int i,int j){return (!(cnt[i][0]-cnt[j][0])||!(cnt[i][1]-cnt[j][1])||!(cnt[i][2]-cnt[j][2]));}
inline int cha(int x){x--;return (x<0?2:x);}
int bel[maxn],tot,st[maxn];
inline ll calc(int i,int j,int a,int b){return sum[i][b]-sum[j][b]-1ll*cnt[j][a]*(cnt[i][b]-cnt[j][b]);}
ll dp[maxn];
inline void to(int i,int j){
	if(j>=i) return;
	if(!(cnt[i][0]-cnt[j][0])) chkx(dp[i],dp[j]+calc(i,j,1,2));
	if(!(cnt[i][1]-cnt[j][1])) chkx(dp[i],dp[j]+calc(i,j,2,0));
	if(!(cnt[i][2]-cnt[j][2])) chkx(dp[i],dp[j]+calc(i,j,0,1));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T_;a[0]=-1;
	while(T_--){
		cin>>n;tot=0;
		for(int i=1;i<=n;i++){
			cin>>ch;a[i]=ch-'A';
			for(int o=0;o<3;o++) cnt[i][o]=cnt[i-1][o],sum[i][o]=sum[i-1][o];
			cnt[i][a[i]]++;sum[i][a[i]]+=cnt[i][cha(a[i])];
			if(a[i]^a[i-1]){st[++tot]=i;}
			bel[i]=tot;
		}st[++tot]=n+1;
		dp[0]=0;
		for(int i=1,j=0;i<=n;i++){
			while(!chk(i,j)) j++;
			dp[i]=0;to(i,j);to(i,st[bel[j]+2]-1);
		}
		cout<<dp[n]<<'\n';
	}
	return 0;
}
```

upd：感谢评论区指出问题，更正了结论一的证明。

## 分析

<1> 尝试转化题目条件，我们通过手玩/猜能够发现以下两个结论：

1. “可以用不超过 $m$ 的总时间还原”$\iff \sum |p_i-i|\leq 2m$。

	证明：一方面 $\sum |p_i-i|\leq 2m$ 是必要的，因为初始状态时 $\sum |p_i-i|=0$ 而每次操作后其变化量 $|p_i-i|-|p_i-j|+|p_j-j|-|p_j-i|\leq 2|i-j|$。
    
   另一方面 $\sum |p_i-i|\leq 2m$ 也是充分的。在任意一个未被还原的排列中，我们一定能够找到一对满足 $p_j\leq i<j\leq p_i$ 的 $(i,j)$（找出**最小的** $p_j$ 满足 $p_j<j$，则此时有 $[p_1,p_2,\dots,p_{p_j-1}]=[1,2,\dots,p_j-1]$。那么显然一定存在 $p_j\leq i<j$ 使得 $p_i\geq j$，否则 $p_1 ,p_2,\dots,p_j$ 均 $<j$，无法构成排列），不断对找出的 $(i,j)$ 进行操作即可。
   
2. “$n$ 次交换操作结束后，就完成了对卡片的排列”$\iff$ 排列置换环数量为偶数。

	证明：显然每次选两个不同位置交换会使得置换环数量的奇偶性改变。
    
<2> 对 $\sum |p_i-i|\leq 2m$ 且 置换环数量为偶数的排列计数：

- 注意到 $\sum |p_i-i|=2\sum [p_i>i](p_i-i)$，考虑对置换环形态做 dp，只记录环里上升边（即 $i\rightarrow j\ (i<j)$ 的边）的贡献。

- 枚举值域，从小到大插入每个数。记 $f_{i,j,k,op}$ 表示考虑了 $1\sim n$ 这些数，此时有 $j$ 条链、上升边的总贡献为 $k$、置换环奇偶性为 $op$ 的方案数。（为了方便转移，我们需要对每个链尾 $x$ 额外加上 $i-x$ 的贡献。）

- 转移是简单的，因为插入一个数 $i+1$ 只有六种可能的情况（作为一条新链；作为自环；接在某条链前面；接在某条链后面；把某两条链合并；把某条链变成环）：

	$$
   \left\{
  	\begin{aligned}
   &f_{i+1,j+1,p+j,op}\gets f_{i+1,j+1,p+j,op}+f_{i,j,p,op}\\
   &f_{i+1,j+1,p+j,1-op}\gets f_{i+1,j+1,p+j,1-op}+f_{i,j,p,op}\\
   &f_{i+1,j,p+j,op}\gets f_{i+1,j,p+j,op}+f_{i,j,p,op}\times j\\
   &f_{i+1,j,p+j,op}\gets f_{i+1,j,p+j,op}+f_{i,j,p,op}\times j\\
   &f_{i+1,j-1,p+j,op}\gets f_{i+1,j-1,p+j,op}+f_{i,j,p,op}\times j\times (j-1)\\
   &f_{i+1,j-1,p+j,1-op}\gets f_{i+1,j-1,p+j,1-op}+f_{i,j,p,op}\times j\\
   \end{aligned}
   \right.
   $$
   
- 注意到第二维的值域只有 $O(\sqrt m)$，总时间复杂度 $O(nm\sqrt m)$，可以通过本题。但是赛时被卡常了。被卡常了。被卡常了。被卡常了。被卡常了。

## 代码

核心代码如下。

```cpp
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define int long long
#define N 505
#define M 5005
#define B 75

int T,n,m,dp[2][B][M][2],ans[1005];
vector <pair<int,int>> qu[N];

signed main()
{
	cin>>T;
	for(int i=1;i<=T;i++) cin>>n>>m,qu[n].pb(mp(m,i));
	dp[0][0][0][0]=1;
	for(int i=0;i<=500;i++)
	{
		memset(dp[(i+1)&1],0,sizeof(dp[(i+1)&1]));
		for(int j=0;j<=71;j++)
		{
			for(int p=j*(j-1)/2;p+j*(j+1)/2<=5000;p++)
			{
				for(int op=0;op<2;op++)
				{
					int nr=dp[i&1][j][p][op];
					dp[(i+1)&1][j+1][p+j][op]=(dp[(i+1)&1][j+1][p+j][op]+nr)%mod;
					dp[(i+1)&1][j][p+j][op^1]=(dp[(i+1)&1][j][p+j][op^1]+nr)%mod;
					dp[(i+1)&1][j][p+j][op]=(dp[(i+1)&1][j][p+j][op]+nr*j)%mod;
					dp[(i+1)&1][j][p+j][op]=(dp[(i+1)&1][j][p+j][op]+nr*j)%mod;
					if(j) dp[(i+1)&1][j-1][p+j][op]=(dp[(i+1)&1][j-1][p+j][op]+nr*j*(j-1))%mod;
					if(j) dp[(i+1)&1][j-1][p+j][op^1]=(dp[(i+1)&1][j-1][p+j][op^1]+nr*j)%mod;
				}
			}
		}
		for(auto j:qu[i])
		{
			for(int p=0;p<=j.fi;p++) ans[j.se]=(ans[j.se]+dp[i&1][0][p][0])%mod;
		}
	}
	for(int i=1;i<=T;i++) cout<<ans[i]<<endl;
}
```

[题目传送门](https://www.luogu.com.cn/problem/P3262)

这是一道特殊的树形动态规划。

普通的树形动态规划普遍表示此节点选不选的状态，并对其它节点产生影响，此题显然不可行。

由于只对参战的平民数有 $m$ 的限制，考虑 $dp_{i,j}$ 表示对于根节点为 $i$ 的子树，共有 $j$ 个平民参战，整棵子树的最大总贡献度。

显然，可根据当前点参军还是善后遍历其下子树，回溯后算最大总贡献度可通过枚举左右子树各有多少平民参军。

最后统计答案，只取不多于 $m$ 个平民参战的状态作为可能答案。

**有一点注意：$dp_{i,j}$ 需重复使用，每次使用前初始化！**

------------
代码：

------------
```cpp
#include<bits/stdc++.h>
#define p_num 1<<n
#define lson pos<<1
#define ran 1<<(n-1)
#define rson pos<<1|1
#define t_ran 1<<base
using namespace std;
const int number=15;
const int range=2005;
bool flag[range];
int n,m,ans,pos_num,dp[range][range],val[range][number][2];
void dfs(int pos,int base)
{
	for(int i=0;i<=t_ran;i++) dp[pos][i]=0;
	if(!base)
    {
        for(int i=1;i<n;i++) (flag[i])?(dp[pos][1]+=val[pos][i][0]):(dp[pos][0]+=val[pos][i][1]);
        return ;
    }
	flag[base]=0,dfs(lson,base-1),dfs(rson,base-1);
	for(int i=0;i<=(t_ran>>1);i++) for(int j=0;j<=(t_ran>>1);j++) dp[pos][i+j]=max(dp[pos][i+j],dp[lson][i]+dp[rson][j]);
	flag[base]=1,dfs(lson,base-1),dfs(rson,base-1);
	for(int i=0;i<=(t_ran>>1);i++) for(int j=0;j<=(t_ran>>1);j++) dp[pos][i+j]=max(dp[pos][i+j],dp[lson][i]+dp[rson][j]);
	return ;
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=ran;i<p_num;i++) for(int j=1;j<n;j++) scanf("%d",&val[i][j][0]);
	for(int i=ran;i<p_num;i++) for(int j=1;j<n;j++) scanf("%d",&val[i][j][1]);
	dfs(1,n-1);
	for(int i=0;i<=m;i++) ans=max(ans,dp[1][i]);
	printf("%d",ans);
	return 0;
}
```

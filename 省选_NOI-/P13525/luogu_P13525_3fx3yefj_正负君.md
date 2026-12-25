树形 DP、容斥。

## 题意

有 $n$ 对已经分手的伴侣，第 $i$ 对中男性坐在 $L_i$，女性坐在 $R_i$，满足 $L_i<R_i$，且所有区间不存在交叉。

现在要重新组成 $n$ 对伴侣，满足：

1. 每对由一男一女组成，每个人恰好出现一次；
2. 不能和自己的原配配对；
3. 若男性坐 $l$，女性坐 $r$，必须 $l<r$。

求合法方案数。

## 思路

由于区间不存在交叉，任意两个区间要么不相交，要么一个完全包含另一个。因此可以把每个区间 $(L_i,R_i)$ 看成一个节点，按照包含关系建出一片森林。

接下来做树形 DP。

设 $f_{u,j}$ 表示只考虑以 $u$ 为根的子树，所有配对完成后，从 $u$ 的祖先方向还有 $j$ 个可用空位时的方案数，可以理解为外部可供子树内男性选择的女性位置。

对于叶子节点，它自己的男性和女性不能配对，因此 $f_{u,j}=j-1$。

对于非叶子节点 $u$，枚举它的儿子 $v$。先暂时允许 $u$ 的男性和 $u$ 的女性配对：

- 若 $u$ 的男性占用一个外部空位，则 $u$ 的女性空出来，可以作为儿子们的额外空位，因此每个儿子在 $j+1$ 个空位下贡献了 $f_{v,j+1}$；
- 若 $u$ 的男性和 $u$ 的女性配对，这是非法情况，此时儿子们只有 $j$ 个空位，贡献为 $f_{v,j}$。

因此转移为

$$
f_{u,j}
=
j\prod_{v\in\operatorname{son}(u)}f_{v,j+1}
-
\prod_{v\in\operatorname{son}(u)}f_{v,j}
$$

其中第一项对应先允许原配，第二项容斥掉原配的情况。

最终，对于森林中的每个根 $u$，它没有祖先方向的空位，所以取 $j=1$。答案为

$$
\prod_{u\in\operatorname{root}} f_{u,1}
$$

时间复杂度为 $O(n^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3010,MOD=1e9+7;
int n,T;
int l[N],r[N],id[N],st[N],top;
int head[N],to[N],ne[N],ec;
int dp[N][N],ans;
int q[N],tot;
bool cmp(int x,int y)
{
  return l[x]<l[y];
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  while(T--)
  {
    cin>>n;
    for(int i=1; i<=n; ++i)
    {
      cin>>l[i]>>r[i];
      id[i]=i;
      head[i]=0;
    }
    ec=0;
    sort(id+1,id+n+1,cmp);
    top=0;
    tot=0;
    for(int i=1; i<=n; ++i)
    {
      int u=id[i];
      while(top&&r[st[top]]<l[u])--top;
      if(top)
      {
        int v=st[top];
        to[++ec]=u;
        ne[ec]=head[v];
        head[v]=ec;
      }
      else q[++tot]=u;
      st[++top]=u;
    }
    for(int i=n; i>=1; --i)
    {
      int u=id[i];
      for(int j=1; j<=n; ++j)
      {
        long long x=1,y=1;
        for(int k=head[u]; k; k=ne[k])
        {
          int v=to[k];
          x=x*dp[v][j+1]%MOD;
          y=y*dp[v][j]%MOD;
        }
        dp[u][j]=(1LL*j*x-y+MOD)%MOD;
      }
    }
    ans=1;
    for(int i=1; i<=tot; ++i)
      ans=1LL*ans*dp[q[i]][1]%MOD;
    cout<<ans<<'\n';
  }
  return 0;
}

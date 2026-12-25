轮廓线 DP。

## 题意

给定一个大小为 $n\times m$ 且只有 $0/1/2$ 的矩阵 $a$。$0$ 表示不可标记，$1$ 表示可以标记，$2$ 表示必须标记，不能存在两个相邻的标记点，求最大标记点数与方案数。

其中 $n\times m\le 400$

## 题意

容易发现 $\min(n,m)\le 20$，可以状压。挨个填，一眼轮廓线 DP。开个二元组记一下方案：更大的直接替换，相同的累加。

枚举 $(i,j)$ 与当前轮廓线状态 $mask$。如果 $a_{i,j}\ne 2$，且 $mask$ 在这一位是不放的，那么 $(i-1,j)$ 的放和不放都可以转移；如果 $a_{i,j}\ne 0$，且 $mask$ 当前放但左边不放，那可以从 $(i-1,j)$ 不放的状态转移。

可以滚动数组优化空间，因为 $(i,j)$ 只依赖于 $(i,j-1)$，只记录前继状态 $pre$ 和现在的状态 $cur$。时间复杂度为 $O(nm2^{\min(n,m)})$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<cstring>
#include<cmath>
using namespace std;
const int N=410,mod=998244353;
int n,m,a[N][N];
string str[N];
struct DP
{
  int val,cnt;
} f[2][1<<(int)sqrt(N)],ans;
void chkmax(DP&a,DP&b,int delta)
{
  if(b.cnt==-1)return;
  int now=b.val+delta;
  if(a.cnt==-1||now>a.val)
  {
    a.val=now;
    a.cnt=b.cnt;
  }
  else if(a.val==now)(a.cnt+=b.cnt)%=mod;
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n>>m;
  memset(f,-1,sizeof f);
  int cur=0,pre=1;
  for(int i=1; i<=n; ++i)cin>>str[i],str[i]=" "+str[i];
  if(n>=m)for(int i=1; i<=n; ++i)for(int j=1; j<=m; ++j)a[i][j]=str[i][j]-'0';
  else
  {
    for(int j=1; j<=m; ++j)for(int i=1; i<=n; ++i)a[j][i]=str[i][j]-'0';
    swap(n,m);
  }
  f[pre][0]= {0,1};
  for(int i=1; i<=n; ++i)for(int j=1; j<=m; ++j,swap(cur,pre))for(int mask=0,up,left; mask<1<<m; ++mask)
      {
        f[cur][mask]= {0,-1};
        up=mask>>j-1&1;
        left=j==1?0:mask>>j-2&1;
        if(a[i][j]!=2&&!up)
        {
          chkmax(f[cur][mask],f[pre][mask],0);
          chkmax(f[cur][mask],f[pre][mask|1<<j-1],0);
        }
        if(a[i][j]!=0&&up==1&&left==0)chkmax(f[cur][mask],f[pre][mask&~(1<<j-1)],a[i][j]==1);
      }
  ans= {0,-1};
  for(int mask=0; mask<1<<m; ++mask)chkmax(ans,f[pre][mask],0);
  cout<<ans.val<<' '<<ans.cnt<<'\n';
  return 0;
}
```

::::

期望 DP。

## 题意

给定一个长度为 $n$ 的排列 $a$。每次操作会等概率随机选择一个整数 $k$，并将排列 $a$ 中的前缀区间 $[1,k]$ 和后缀区间 $[k+1,n]$ 分别进行升序排序。

你需要求出，使得最终排列完全升序有序的期望操作次数。

## 思路

一开始 $a$ 是乱序的，先选择一个 $k$，然后 $[1,k]$ 和 $[k+1,n]$ 分别升序，记第一次选 $k$ 的期望操作次数为 $E_k$，则最终答案为 $ans=1+\frac 1 n\sum_{i=1}^n E_i$，有 $E_n=0$。

下面来求 $E_i$，$[1,k]$ 升序后，区间 $[1,{\rm mex}_{i=1}^k a_i-1]$ 和 $[\max_{i=1}^k a_i+1,n]$ 完全归位，接下来再次选择这些区间内的 $k$ 去操作，会全部变为升序。重要的是区间 $[{\rm mex}_{i=1}^k a_i,\max_{i=1}^k a_i]$，选择在这之中的 $k$ 会使得这个区间缩小，会有越来越多的元素归位，转移这些的期望即可。

设 $f_{l,r}$ 表示仍需要操作区间 $[l,r]$ 的期望次数，是一个不断缩减的过程，通过枚举 $[l,r]$ 中的数，可以通过值对应的下标 $pos$ 来确定在左边还是右边来转移，则有方程

$$
f_{l,r}=\frac{\sum_{i=l}^{r-1}[pos_i<k]f_{l,i}+\sum_{i=l}^{r-1}[pos_i>k]f_{i+1,r}+f_{l,r}}{n}+1
$$

移项得

$$
f_{l,r}=\frac{\sum_{i=l}^{r-1}[pos_i<k]f_{l,i}+\sum_{i=l}^{r-1}[pos_i>k]f_{i+1,r}+n}{n-1}
$$

单次求 $E$ 朴素是 $O(n^3)$，注意到 $[pos_i<k]$ 可以前缀和优化 $[pos_i>k]$ 可以后缀和优化，可以做到 $O(n^2)$，总时间复杂度为 $O(n^3)$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<algorithm>
#include<vector>
#define int long long
using namespace std;
const int N=510,mod=998244353,INF=1e18;
int T,n,inv,ans,mex,maxx,a[N],b[N],pos[N],f[N][N],s1[N][N],s2[N][N];
int pow(int x,int p)
{
  int base=x,res=1;
  while(p)
  {
    if(p&1)(res*=base)%=mod;
    (base*=base)%=mod;
    p>>=1;
  }
  return res;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  while(T--)
  {
    cin>>n;
    for(int i=1; i<=n; ++i)cin>>a[i];
    bool sorted=true;
    for(int i=1; i<=n; ++i)if(a[i]!=i)
      {
        sorted=false;
        break;
      }
    if(sorted)
    {
      cout<<0<<'\n';
      continue;
    }
    inv=pow(n-1,mod-2);
    ans=0;
    for(int k=1; k<=n; ++k)
    {
      for(int i=0; i<=n+1; ++i)for(int j=0; j<=n+1; ++j)f[i][j]=s1[i][j]=s2[i][j]=0;
      maxx=-INF;
      mex=0;
      for(int i=1; i<=n; ++i)b[i]=a[i];
      sort(b+1,b+k+1);
      sort(b+k+1,b+n+1);
      for(int i=1; i<=n; ++i)pos[b[i]]=i;
      for(int len=1; len<=n; ++len)for(int l=1,r=len; r<=n; ++l,++r)
        {
          f[l][r]=(s1[l][r-1]+s2[l+1][r]+n)*inv%mod;
          s1[l][r]=(s1[l][r-1]+(pos[r]<k?f[l][r]:0))%mod;
          s2[l][r]=(s2[l+1][r]+(pos[l]>k?f[l][r]:0))%mod;
        }
      vector<int>temp;
      for(int i=1; i<=k; ++i)
      {
        temp.push_back(a[i]);
        maxx=max(maxx,b[i]);
      }
      sort(temp.begin(),temp.end());
      for(int x:temp)
      {
        if(x!=mex+1)break;
        mex=x;
      }
      ++mex;
      (ans+=f[mex][maxx])%=mod;
    }
    ans=(ans*pow(n,mod-2)+1)%mod;
    cout<<ans<<'\n';
  }
  return 0;
}
```

::::

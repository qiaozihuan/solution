#### 我会爆搜！
注意到 $k$ 很大不能直接爆搜因此要对环处理一下，然后爆搜即可。

期望得分 15。（大部分人的部分分）

#### 我会背包！
每个点只有一条出边，我们对 $i$ 连一条到 $a_i$ 的边，那么这个图就是一个有向无环图套几个环。对于不在环上的一个点，如果它有入边，那么直接判定不合法，因为走 $n+k$ 步必然是要经过一个环的，而它不在环上，所以就不可能从它几条入边所连接的点到达它。对于其余不在环上的点，我们只需要确定最终图的几个环的形态后给它连一条到 $a_i$ 回退 $n+k-1$ 步到的点即可，于是之后不用考虑它们。

把不在环上的点去掉，图就变成了几个环。设有 $cnt_l$ 个环长为 $l$ 的环。找环很简单，只需要把遍历过的点标记，然后枚举点 $i$ 如果它没被访问就一直遍历它出边连接的点直到 $x$ 遍历过，期间把所有遍历到的点加入一个有序容器中，最后遍历一遍容器看是否有 $x$。同时所求图显然也是几个环，其中环长为 $l$ 的环在原图中必然被拆分为 $\operatorname{gcd}(l,n+k)$ 个长度为 $\dfrac{l}{\operatorname{gcd}(l,n+k)}$ 的环。于是我们开 $n$ 个完全背包，枚举 $l$，把 $\operatorname{gcd}(l,n+k)$ 丢到第 $\dfrac{l}{\operatorname{gcd}(l,n+k)}$ 个背包，最后检查每个背包是否能凑出 $cnt_i$ 即可。第 $i$ 个背包显然只要开到 $cnt_i$ 即可。

期望得分 70。

Code：（C++20)
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<set>
#include<queue>
using namespace std;
int T,n,k,res;
int a[500005],in[500005],flag[500005],cntCycleLen[500005];
vector<int> f[500005];
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>T;
  auto findCycle=[&](int n,int cntCycleLen[]) {
    static int v[500005];
    vector<int> path;
    memset(v,0,sizeof(int)*(n+1));
    memset(cntCycleLen,0,sizeof(int)*(n+1));
    for(int i=1,cur;i<=n;i++) {
      cur=i;
      path.clear();
      while(v[cur]==0) {
        v[cur]=1;
        path.emplace_back(cur);
        cur=a[cur];
      }
      for(int j=0;j<path.size();j++)
        if(path[j]==cur) {
          cntCycleLen[path.size()-j]++;
          break;
        }
    }
  };
  while(T--) {
    cin>>n>>k;
    memset(in,0,sizeof(int)*(n+1));
    memset(flag,0,sizeof(int)*(n+1));
    for(int i=1;i<=n;i++) {
      cin>>a[i];
      in[a[i]]++;
    }
    for(int i=1;i<=n;i++)
      if(in[i])
        flag[a[i]]=1;
    res=true;
    for(int i=1;i<=n;i++)
      if(in[i] && flag[i]==0) {
        res=0;
        break;
      }
    if(res) {
      findCycle(n,cntCycleLen);
      for(int i=1;i<=n;i++) {
        f[i].clear();
        f[i].resize(cntCycleLen[i]+1);
        f[i][0]=1;
	  }
	  for(int l=1,i;l<=n;l++) {
	    int g=gcd(l,n+k);
	    i=l/g;
	    for(int j=g;j<=cntCycleLen[i];j++)
	      f[i][j]|=f[i][j-g];
	  }
	  for(int i=1;i<=n;i++)
	    if(f[i][cntCycleLen[i]]==0) {
	      res=0;
	      break;
	    }
	}
	cout<<string(res?"Yes":"No")<<'\n';
  }
}

```

#### 我注意力惊人！
注意到我们不需要每次都花那么多的时间更新背包，每个背包中的所有数实际上都是最小数的倍数，因此只需要存最小数即可，最后判断每个最小数能否整除 $cnt_i$。

$\operatorname{gcd}(l,n+k)$ 可以尝试直接用库函数，发现若运气不好会成功地 TLE 一个点仍然 70 分，要看评测机心情（不吸氧肯定挂）。以下是代码：（C++20）
:::info[点击展开]
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<set>
#include<queue>
using namespace std;
int T,n,k,res;
int a[500005],in[500005],flag[500005],cntCycleLen[500005],f[500005];
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>T;
  auto findCycle=[&](int n,int cntCycleLen[]) {
    static int v[500005];
    vector<int> path;
    memset(v,0,sizeof(int)*(n+1));
    memset(cntCycleLen,0,sizeof(int)*(n+1));
    for(int i=1,cur;i<=n;i++) {
      cur=i;
      path.clear();
      while(v[cur]==0) {
        v[cur]=1;
        path.emplace_back(cur);
        cur=a[cur];
      }
      for(int j=0;j<path.size();j++)
        if(path[j]==cur) {
          cntCycleLen[path.size()-j]++;
          break;
        }
    }
  };
  while(T--) {
    cin>>n>>k;
    memset(in,0,sizeof(int)*(n+1));
    memset(flag,0,sizeof(int)*(n+1));
    for(int i=1;i<=n;i++) {
      cin>>a[i];
      in[a[i]]++;
    }
    for(int i=1;i<=n;i++)
      if(in[i])
        flag[a[i]]=1;
    res=true;
    for(int i=1;i<=n;i++)
      if(in[i] && flag[i]==0) {
        res=0;
        break;
      }
    if(res) {
      findCycle(n,cntCycleLen);
      memset(f,0x3F,sizeof(int)*(n+1));
      for(int l=1,g;l<=n;l++) {
        g=gcd(l,n+k);
        f[l/g]=min(f[l/g],g);
      }
      for(int i=1;i<=n;i++)
        if(cntCycleLen[i]%f[i]) {
          res=0;
          break;
		}
	}
	cout<<string(res?"Yes":"No")<<'\n';
  }
}

```
:::

因此需要通过筛质数，记录每个数的最小质因子 $low_i$ 以线性求得 $\operatorname{gcd}(l,n+k)$ 记为 $d_l$，求的方式显然 $d_l$ 可以由 $\dfrac{l}{low_l}$ 转移来，若 $d_{low_l}\times low_l$ 能整除 $n+k$，则 $d_l=d_{low_l}\times low_l$，否则 $d_l=d_{low_l}$，$d_1=1$。每次更新为 $f_{\frac{l}{d_l}}=\operatorname{min}\{f_{\frac{l}{d_l}},d_l\}$。设筛 $1$ 至 $n$ 中的质数的时间复杂度为 $T(n)$，总时间复杂度 $O(T(N)+\sum n)$。

AC Code：（C++20）
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<set>
#include<queue>
using namespace std;
int T,n,k,res;
int a[500005],low[500005],in[500005],flag[500005],cntCycleLen[500005],f[500005],d[500005];
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>T;
  auto findCycle=[&](int n,int cntCycleLen[]) {
    static int v[500005];
    vector<int> path;
    memset(v,0,sizeof(int)*(n+1));
    memset(cntCycleLen,0,sizeof(int)*(n+1));
    for(int i=1,cur;i<=n;i++) {
      cur=i;
      path.clear();
      while(v[cur]==0) {
        v[cur]=1;
        path.emplace_back(cur);
        cur=a[cur];
      }
      for(int j=0;j<path.size();j++)
        if(path[j]==cur) {
          cntCycleLen[path.size()-j]++;
          break;
        }
    }
  };
  auto sieve=[&](int n,int low[]) {
    vector<int> isprime(n+5,1);
    isprime[0]=isprime[1]=0;
    for(int i=2;i<=n;i++)
      if(isprime[i]) {
        low[i]=i;
        for(int j=i;1ll*i*j<=n;j++)
          if(isprime[i*j]) {
            isprime[i*j]=0;
            low[i*j]=i;
          }
      }
  };
  sieve(5E05,low);
  d[1]=1;
  while(T--) {
    cin>>n>>k;
    memset(in,0,sizeof(int)*(n+1));
    memset(flag,0,sizeof(int)*(n+1));
    for(int i=1;i<=n;i++) {
      cin>>a[i];
      in[a[i]]++;
    }
    for(int i=1;i<=n;i++)
      if(in[i])
        flag[a[i]]=1;
    res=true;
    for(int i=1;i<=n;i++)
      if(in[i] && flag[i]==0) {
        res=0;
        break;
      }
    if(res) {
      findCycle(n,cntCycleLen);
      memset(f,0x3F,sizeof(int)*(n+1));
      for(int l=1;l<=n;l++) {
        if(l>1) {
          d[l]=d[l/low[l]];
          if((n+k)%(d[l]*low[l])==0)
            d[l]=d[l]*low[l];
        }
        f[l/d[l]]=min(f[l/d[l]],d[l]);
      }
      for(int i=1;i<=n;i++)
        if(cntCycleLen[i]%f[i]) {
          res=0;
          break;
		}
	}
	cout<<string(res?"Yes":"No")<<'\n';
  }
}

```

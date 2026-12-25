Slope Trick 板子。

首先考虑朴素的转移，令 $g_i(x)$ 表示考虑前 $i$ 个数，$Y_i=x$，前 $i$ 个数代价最小值，记 $\pmb{I}_{[L,R]}$ 为区间 $[L,R]$ 的指示函数，则
$$
\begin{aligned}
g_i(x)&=|x-a_i|+\min_{y\in[x-B,x-A]}f_{i-1}(y)\\
&=|x-a_i|+\min_{y\in\mathbb{R}}(f_{i-1}(y)+\pmb{I}_{[A,B]}(x-y))
\end{aligned}
$$
$\min$ 内部为两个凸函数的卷积下确界仍是凸函数，左侧绝对值函数是凸函数，由于凸函数的线性组合仍然是凸函数，所以 $g_i$ 为凸函数，可以考虑运用 Slope Trick 优化。

更加精细的分析每个 $g_i$ 的定义域，可以发现其为 $[1+(i-1)A,Q-(n-i)A]$，每个函数定义域不同，不太方便直接优化。

令 $Z_i=Y_i-(i-1)A$，那么要求转化为 $Z_i\in[1,Q-(n-1)A]$，下记 $M=Q-(n-1)A$，$C=B-A$，此时可以写出同样定义的函数 $f_i(x)$ 的转移
$$
f_i(x)=|x-a_i'|+\min_{y\in[x-C,x]}f_{i-1}(y)
$$
同样可以分析出 $f_i$ 为凸函数，且每层定义域相同，维护斜率为负数的拐点堆和斜率为整数的拐点堆，考虑上 $[1,M]$ 的定义域限制就可以套路地转移了，时间复杂度 $O(n\log n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using i64=long long;
using namespace std;
constexpr int N=5e5+10;

int n;
i64 x,m,ans,A,B,C,tagL,tagR;
priority_queue<i64> heapL;
priority_queue<i64,vector<i64>,greater<i64>> heapR;

int main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n>>m>>A>>B,C=B-A,m-=(n-1)*A;
  for(int _=0;_<n;++_){
    cin>>x,x-=_*A;
    if(x<1)ans+=1-x,x=1;
    if(x>m)ans+=x-m,x=m;
    if(_)tagR+=C;
    if(heapR.size()&&heapR.top()+tagR>m)while(heapR.size())heapR.pop();
    i64 l=1,r=m;
    if(heapL.size())l=heapL.top()+tagL;
    if(heapR.size())r=heapR.top()+tagR;
    if(x<l){
      ans+=l-x;
      if(heapL.size())heapL.pop();
      heapR.emplace(l-tagR),heapL.emplace(x-tagL),heapL.emplace(x-tagL);
    }else if(x<=r){
      heapL.emplace(x-tagL),heapR.emplace(x-tagR);
    }else{
      ans+=x-r;
      if(heapR.size())heapR.pop();
      heapL.emplace(r-tagL),heapR.emplace(x-tagR),heapR.emplace(x-tagR);
    }
  }
  cout<<ans<<endl;
  return 0;
}
```
:::

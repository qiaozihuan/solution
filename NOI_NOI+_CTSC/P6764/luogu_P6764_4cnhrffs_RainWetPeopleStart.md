感觉这场很幽默，三个题都不困难。

首先，假设我们求出了 $ok_i$ 表示 $y=i$ 时是否存在可能的 $x$。

这样就可以贪心，维护一个 $pos$ 表示当前已经覆盖上了 $0\sim pos$，每次选取最大的位置 $j$ 满足 $ok_j=1$ 且 $j\le pos+1$。然后覆盖区间 $[j,j+m-1]$ 即可。

如果覆盖完后 $pos$ 不变或找不到 $j$，无解。否则就更新 $pos$ 并将答案加 $1$，$pos$ 到序列结尾的时候直接返回答案即可。

如何求 $ok_i$ 呢？直接枚举 $x$ 并 check 是 $O(nm^2)$ 的，需要优化。

发现其实我们不需要判断后面的部分，可以 DP，$f_{i,j}$ 表示 $y=i$，$x=j$ 时能覆盖的最大长度。转移可以直接从 $f_{i+1,(j+1)\bmod m}$ 转移过来，不过需要保证 $C_i\in B_j$。这样复杂度 $O(nm)$。

发现我们可以只枚举满足 $C_i\in B_j$ 的 $j$，复杂度 $O(n\times f(k))$，注意这里要用滚动数组。

设 $\sum f(k)^2 =S$，复杂度 $O(n\sqrt S)$。

代码：

```cpp
//#include "paint.h"
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n,m,k;
int c[N];vector<int> vec[N];
int f[2][N];bool ok[N];
int solve(){
    memset(f,0,sizeof(f));
    for(int i=n-1;i>=0;i--){
        for(auto ed:vec[c[i]]){
            f[i&1][ed]=f[(i+1)&1][(ed+1)%m]+1;
            if(f[i&1][ed]>=m) ok[i]=1;
        }
        for(auto ed:vec[c[i+1]]){
            f[(i+1)&1][ed]=0;
        }
    }
    int it=0,mx=0,now=0,res=0;
    while(now<n){
        while(it<=now){
            if(ok[it]) mx=max(mx,it+m);it++;
        }
        if(mx<=now) return -1;
        res++;now=mx;
    }return res;
}
int minimumInstructions(
    int N, int M, int K, std::vector<int> C,
    std::vector<int> A, std::vector<std::vector<int>> B) {
    n=N,m=M,k=K;
    for(int i=0;i<n;i++) c[i]=C[i];
    for(int i=0;i<m;i++)for(auto ed:B[i])vec[ed].push_back(i);
    return solve();
}
```

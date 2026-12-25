## 前言

四倍猫粮。

## Solution

不难注意到，这道题就不是让你区间 DP 做的。

我们考虑一些线性 DP 状的东西，考虑 $f_{i}$ 表示合并到 $a_i$ 的答案。

如果我们能知道以 $i$ 为结尾的所有能合并成一个数的区间，那么转移就是显然的 $f_{i} \gets \min(f_i,f_{j} + 1)$。

考虑若存在 $j$ 使得 $[j,i]$ 能合并成一个 $v$，则不难发现 $j$ 之前的是一个类似子问题的东西，即以 $j-1$ 结尾的能合并成 $v$ 的区间。

把这个东西和 $[j,i]$ 一拼，就能得到以 $i$ 结尾合并成 $v+1$ 的区间。

---

直觉告诉我们，这样的区间数量不会很多。事实上，考虑构造一个所有数相等的序列，我们可以得到最大可合并区间数量只有 $O(n\log n)$。

而显然这样的序列一定能得到最大的可合并区间数。

又不难发现，以 $i$ 结尾的所有可合并区间对应的值，是从 $a_i$ 开始的一个区间。

因此考虑用 `vector` 记录下来所有的可能的转移点，暴力转移就是对的。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

int n;
int a[1000010];
vector<int> g[1000010];
int f[1000010];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];

    for(int i=1;i<=n;i++){
        g[i].push_back(i);
        for(int p=g[i].back()-1;;p=g[i].back()-1){
            if(0<=a[i]+(int)g[i].size()-a[p]-1&&a[i]+(int)g[i].size()-a[p]-1<(int)g[p].size()) 
                g[i].push_back(g[p][(int)g[i].size()+a[i]-a[p]-1]);
            else break;
        }
    }

    for(int i=1;i<=n;i++){
        f[i]=inf;
        for(int x:g[i]) f[i]=min(f[i],f[x-1]+1);
    }
    cout<<f[n]<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::

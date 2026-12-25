### solution 1:

设 $f_i$ 为权值为 $i$ 的完美平衡树的方案数。

可推出转移方程。

$$f_i=\sum_{j=2}^{n}f_{\lfloor\frac{n}{j}\rfloor}$$

该代码的复杂度为 $O(n^2)$，显然通过不了该题。

### solution 2:

然后显然整除分块可以把上面这个转移优化掉的。

时间复杂度为 $O(n^\frac{3}{2})$，效率有了明显的提升。

然后你看到了 $n \leq 10^9$，所以这个做法也寄了。

### solution 3:

我们可以参考杜教筛，先预处理一些 $f$ ，这时代码效率便会有极大的提升。

算法的复杂度立刻降为 $O(n^\frac{3}{4})$，可通过 $n \leq 10^9$ 的数据。

### code

```cpp
#include<bits/stdc++.h>

#define int long long  //记得开long long

using namespace std;

constexpr int N=4e4;  //杜教筛筛前40000个

unordered_map<int, int> f;  //记得开unordered_map!

int n;
int rem[N];  //预处理数组

int dfs(int w)
{
    if(w<N) return rem[w];  //如果被预处理过直接返回预处理的结果
    if(f.find(w)!=f.end()) return f[w];  //记忆化搜索
    int ans=0;
    int r=0;
    for(int l=2;l<=w;l=r+1) 
    {
        r=w/(w/l);
        ans+=dfs(w/l)*(r-l+1);
    }
    return f[w]=ans;
}

signed main()
{
    rem[1]=1;
    cin>>n;
    //预处理
    int r=0;
    for(int w=2;w<N;w++) 
    {
        for(int l=2;l<=w;l=r+1) 
        {
            r=w/(w/l);
            rem[w]+=rem[w/l]*(r-l+1);
        }
    }
    cout<<dfs(n);

    return 0;
}
```

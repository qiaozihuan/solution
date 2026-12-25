好题。

我的思路和 [这篇题解](https://www.luogu.com.cn/article/qk48hzb4) 几乎一样，这里把它讲的详细一点。

我们可以把向下挖视为 $+1$（新的第一层在这里开始），向上挖视为 $-1$（一层在这里结束），和前一个格子高度一样视为 $0$（不变）。

那么题目就可以转化为一个括号匹配的问题。只有所有左右括号匹配了，这种方案才合法。

然后，维护一个前缀和 $d_i$。

循环时，把 $d_{i-1}$ 放入小根堆中。如果 $d_i>top$，说明有更优方案可以选择，$ans\leftarrow ans+d_i-top$。其中 $top$ 为堆顶。

为什么直接把 $d_i$ 减去 $top$ 就行？因为堆中存的是前缀和，假设堆顶元素的下标为 $x$，那么选择 $d_i$ 就刚好多出了 $d_i-d_x$ 的收益！

最后，如果反悔成功，就把 $d_x$ 弹出、$d_i$ 入队即可。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2.5e5+10;
int n;
int ans;
int a[N];
int d[N];
priority_queue<int,vector<int>,greater<int>> q;
signed main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;++i)
        cin>>a[i];
    for(int i=1;i<=n;++i)
        d[i]=d[i-1]+a[i];
    for(int i=1;i<=n;++i){
        q.push(d[i-1]);
        if(!q.empty()&&d[i]>q.top()){
            ans+=d[i]-q.top();
            q.push(d[i]);
            q.pop();
        }
    }
    cout<<ans;
    return 0;
}
```
:::

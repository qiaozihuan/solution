设 $f_{i,h}$ 表示，$S_i \to h$ 使得 $[1,i]$ 安全的最小代价。有转移：

$$f_{i,h} = \min_{h-H \le p \le h+H} \left( f_{i-1,p} \right) + |h-S_i|$$

我们考虑 $f_i$ 数组整体的变化，也即

$$f_h \gets \min\limits_{h - H \le p \le h + H}(f_p) + |h-S_i|$$

我们分两步观察：

1. 将 $h$ 点的值改为 $[h-H,h+H]$ 区间值的最小值；
2. 将全局加上 $y=|x-S_i|$ 的绝对值一次函数。

不难归纳发现，$f$ 始终是一个**分段线性的凸函数**。我们考虑维护这个函数的形态。

具体地，将函数以 $k=0$ 的部分为分界，分成左侧和右侧。

考虑转折点的个数、斜率都是 $\mathcal O(n)$ 的，可以用堆来维护转折点。具体地，转折点 $x_0$ 在左侧堆中出现了 $\Delta$ 次就表示，在 $x_0$ 处，斜率增大了 $\Delta$。

这样，考虑 1 操作本质上是两段函数的平移（左侧向左平移 $H$，右侧向右平移 $H$，常函数段延长），于是我们全局打上偏移值即可。

而 2 操作是将 $S_i$ 处转折点的 $\Delta \gets \Delta+2$，直接在对应堆中加入即可。

每次加入之后，需要更新：

+ 当前最左/右段的 $k$ 值；
+ 当前常函数段的高度。

最后常函数段高度即为答案。时间复杂度 $\mathcal O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

int n,H,C,lzy1,lzy2;
priority_queue<int>ql;
priority_queue<int,vector<int>,greater<int>>qr;

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n>>H;
    ql.push(-1);qr.push(0x3f3f3f3f);
    // 中间部分仍为常函数，避免 RE
    for(int i=1,x;i<=n;i++){
        cin>>x;
        lzy1-=H,lzy2+=H;
        int l=ql.top()+lzy1,r=qr.top()+lzy2;
        if(l<=x&&x<=r){ // a[i] 在常函数段, C 不变
            ql.push(x-lzy1);
            qr.push(x-lzy2);
        }else if(x<l){ // a[i] 在左侧，k=-1(x=l) 变成 C 段
            C+=l-x;
            ql.push(x-lzy1);
            ql.push(x-lzy1); // x=a[i] 处 Delta+=2
            qr.push(l-lzy2);ql.pop();
            // ql 最右段 k=1 应放入 qr
        }else{ // a[i] 在右侧，k=1(x=r) 变成 C 段
            C+=x-r;
            qr.push(x-lzy2);
            qr.push(x-lzy2); // x=a[i] 处 Delta+=2
            ql.push(r-lzy1);qr.pop();
            // qr 最左段 k=-1 应放入 ql
        }
    }
    cout<<C;
}
```

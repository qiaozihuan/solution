给出一个简单好想好写的做法。

## 思路

显然重量更小的砝码显然不会比重量更大的砝码更难放。因此考虑二分，只考虑能否放入最轻的几个砝码。

接下来考虑如何判断。

有一个明显的思路，可以将这 $k$ 个砝码从大到小依次放入容器，每次选择剩余容量最大的容器。如果当前最大的剩余容量都不足以放下砝码，就判断不可行。

但这样贪心是否正确？考虑利用题目给出的特殊性质证明。

先感性理解一下，因为砝码重量满足整除关系，所以放入较大的砝码时，对于后面更小的砝码而言，无论放在哪个容器中，都只会占用整数倍份的容量，不会额外浪费空间。因此，较大砝码的放置位置不会影响后续砝码能够使用的总容量，只要能放下就可以直接放入。

然后严谨证明，考虑证明从大到小贪心的正确性。

假设当前处理重量为 $x$ 的砝码。由于题目保证整除关系，此前放入的所有砝码重量都是 $x$ 的整数倍。

设第 $i$ 个容器原始容量为 $w_i$，已放入的砝码总重量为 $s_i$，那么所有容器还能容纳的重量为 $x$ 的砝码数量之和为

$$
\sum_{i=1}^{n}\left\lfloor\frac{w_i-s_i}{x}\right\rfloor=\sum_{i=1}^{n}\left\lfloor\frac{w_i}{x}\right\rfloor-\frac{\sum s_i}{x}。
$$

注意到这个值只与此前放入的砝码总重量有关，与具体放置方案无关。

因此，如果存在合法方案，那么无论此前如何放置更大的砝码，当前都一定有足够的容量放入所有重量为 $x$ 的砝码。每放入一个，该值恰好减少 $1$，所以任意选择能放下它的容器都不会影响可行性。

故从大到小贪心正确。

可以使用 `priority_queue` 维护所有容器的剩余容量，每次取出最大的剩余容量，放入砝码后再插回堆中。

时间复杂度是 $O((n+m)\log n\log m)$，可以通过。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n,m,w[N],c[N];
bool check(int k)
{
    priority_queue<int> q;
    for(int i=1; i<=n; i++)
    {
        q.push(w[i]);
    }
    for(int i=k; i>=1; i--)
    {
        int x=q.top();
        q.pop();
        if(x<c[i])
        {
            return false;
        }
        q.push(x-c[i]);
    }
    return true;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1; i<=n; i++)
    {
        cin>>w[i];
    }
    for(int i=1; i<=m; i++)
    {
        cin>>c[i];
    }
    sort(c+1,c+m+1);
    int l=0,r=m,ans;
    while(l<=r)
    {
        int mid=l+(r-l)/2;
        if(check(mid))
        {
            ans=mid;
            l=mid+1;
        }
        else
        {
            r=mid-1;
        }
    }
    cout<<ans<<"\n";
    return 0;
}
```

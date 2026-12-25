贪心题。

首先猜一个结论：按 $\max(a_i,b_i)$ 升序排序。

证明：如果 $\max(a_i,b_i)>\max(a_{i+1},b_{i+1})$，则可能：

- $b_i>a_{i+1}$，交换一定不会少打，可能会多打一场。
- $a_i>b_{i+1}$，交换没有影响。

结论得证。

接下来，如果相等，则应该先打 $a_i$ 小的。证明显然，因为肯定先打门槛低的。

最后，显然如果 $a_i$ 也相等，那么肯定先打 $b_i$ 小的。

于是我们就做完了。复杂度 $O(n \log n)$。

:::info[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10,mod=1e9+7;
struct node
{
	int x,y;
}a[N];
bool cmp(node x,node y)
{
	if(max(x.x,x.y)!=max(y.x,y.y)) return max(x.x,x.y)<max(y.x,y.y);
	if(x.x!=y.x) return x.x<y.x;
	return x.y<y.y;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].y;
    sort(a+1,a+n+1,cmp);
    int s=0,ans=0;
    for(int i=1;i<=n;i++) if(s<=a[i].x) s=max(s,a[i].y),ans++;
    cout<<ans;
    return 0;
}
```
:::

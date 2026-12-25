## 思路

~~也是在模拟赛中止步于第三个子任务。~~

我们可以~~很容易地~~想到，第三个子任务是可以贪心的。\
贪心思路具体如下：\
把 $a$ 数组从大到小排序，然后进行贪心分配。如果 `Bajtyna` 比 `Bitek` 多，则把当前的数给 `Bitek`，否则就给 `Bajtyna`。\
容易想到这么做是可行的，因为即使 `Bajtyna` 分到的比 `Bitek` 少，由于在 `Bajtyna` 多的时候才会分给 `Bitek`，所以去掉 `Bitek` 最小的一个后 `Bajtyna` 分到的不会比 `Bitek` 少。`Bitek` 同理。

然后我们只需要再进一步：按 $a$ 分完以后得到两个集合，这时不管把哪个给 `Bajtyna` 她都会满足，那只需要把对于 $b$ 的比较大的集合给 `Bitek` 他也能满足。于是我们就得到了一个两全其美的方案。

## AC code

```cpp
#include<iostream>
#include<algorithm>
using namespace std;
typedef long long ll;
const ll N=5e5+10;
ll n,sa,sb,ans[N];
struct node{
	ll a,b,id;
}a[N];
bool cmp(node u,node v){
	return u.a>v.a;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n;
	for(ll i=1;i<=n;i++) cin>>a[i].a,sa+=a[i].a,a[i].id=i;
	for(ll i=1;i<=n;i++) cin>>a[i].b,sb+=a[i].b;
	sort(a+1,a+n+1,cmp);
	ll x=0,y=0,xb=0;
	for(ll i=1;i<=n;i++){
		if(x<y) x+=a[i].a,xb+=a[i].b;
		else y+=a[i].a,ans[a[i].id]=1;
	}
	if(xb>sb-xb) for(ll i=1;i<=n;i++) cout<<(ans[i]?0:1)<<' ';
	else for(ll i=1;i<=n;i++) cout<<ans[i]<<' ';
	return 0;
}
```

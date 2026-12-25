## 思路分析
这是一道反悔贪心的题。

我们先把 $k$ 张优惠券用在 $c_{i}$ 前 $k$ 小的奶牛上，然后再根据反悔贪心的思想进行改变。

那么怎样进行调整优惠券的使用呢？

在这里我们可以开三个优先队列，第一个优先队列存每一头牛的原价，第二个优先队列存 $c_{i}$，第三个优先队列存能优惠的价格，也就是原价和优惠价的差。

注意：在第三个优先队列中存放 $k$ 个 $0$，因为使用了 $k$ 张优惠券，所以就没有补差价这一说了。

然后开始进行反悔，也就是调整使用优惠券的方法。具体操作是：我们可以每一次取出第一个优先队列和第二个优先队列的对头元素出来，按照贪心策略，如果按原价买比按优惠价买并且补上差价便宜的话，我们就就用原价买，否则就按照使用优惠卷来买。最后封印这头牛，让它永题不得再被取出。
## CODE
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=50010;
int n,k,m,s[N],c[N],sign[N];
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q,p;
priority_queue<int,vector<int>,greater<int> > a;
signed main(){
	cin>>n>>k>>m;
	for(int i=1;i<=n;i++){
		cin>>s[i]>>c[i];
		q.push({s[i],i}),p.push({c[i],i});
	}
	for(int i=1;i<=k;++i) a.push(0);
	int sum=0,ans=0;
	while (!q.empty()){
		pair<int,int> tp=q.top(),tc=p.top();
		if (sign[tp.second]){q.pop();continue;}
		if (sign[tc.second]){p.pop();continue;}
		if (tp.first<tc.first+a.top()){
			if(sum+tp.first>m) break;
			sum+=tp.first;
			ans++;
			q.pop();
			sign[tp.second]=true;
		}else {
			if (sum+tc.first+a.top()>m) break;
			sum+=tc.first+a.top();
			ans++;
			p.pop();
			sign[tc.second]=true;
			a.pop();
			a.push({s[tc.second]-c[tc.second]});
		}
	}
	cout<<ans;
	return 0;
}
```

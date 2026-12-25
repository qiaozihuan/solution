# 做法：

这题很明显可以设计一个 $dp_i$，表示前 $i$ 个数划分的极差的最大值的最小值。

可以容易的使用一个平方的转移，也就是转移点 $j$ 从 $0$ 到 $i-k$ 全转移一次。

考虑将这些转移点归为两类，一类是 $dp_j$ 大于等于 $j+1$ 到 $i$ 的极差，另一类是小于的情况。

第一类转移点转移的贡献就是 $dp_j$，而第二类则是 $j+1$ 到 $i$ 的极差。

因为 $j+1$ 到 $i$ 的极差是单调不降的，所以考虑用一个指针去将转移点分成两类点。需要用到单调队列来维护。

对于第一类点取 $dp_j$ 的最小值，而另一类取 $j+1$ 到 $i$ 的极差最小值即可。

# 参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5,inf=1e9;
int a[N],dp[N];
list<int>q1,q2,q3;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,k,ans=0;
	cin>>n>>k;
	for(int i=1,j=0;i<=n;i++){
		cin>>a[i];
		a[i]^=ans;
		while(!q1.empty()&&a[q1.back()]<=a[i]){
			q1.pop_back();
		} 
		while(!q2.empty()&&a[q2.back()]>=a[i]){
			q2.pop_back();
		}
		q1.push_back(i);
		q2.push_back(i);
		if(i<k){
			cout<<"0\n";
			dp[i]=inf;
			ans=0;
			continue;
		}
		while(!q3.empty()&&dp[q3.back()]>dp[i-k]){
			q3.pop_back();
		}
		q3.push_back(i-k);
		while(j<=i-k&&dp[q3.front()]<=a[q1.front()]-a[q2.front()]){
			if(q3.front()==j){
				q3.pop_front();
			}
			if(q1.front()==j+1){
				q1.pop_front();
			}
			if(q2.front()==j+1){
				q2.pop_front();
			}
			j++;
		}
		ans=max(a[j],a[q1.front()])-min(a[j],a[q2.front()]);
		if(!q3.empty()){
			ans=min(ans,dp[q3.front()]);
		}
		dp[i]=ans;
		cout<<ans<<"\n";
	}
	return 0;
}
```

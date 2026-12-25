# P3045

## 前置知识

反悔贪心。

## 题目分析

模拟赛做到了，赛时过了来写一篇题解。

如果你做过反贪的题目的话，你应该能很容易看出来这是一个反贪的题目。

首先对于同一个东西你用卷肯定不会比不用卷劣，这是题目保证的，所以我们先把所有卷都给用掉，选出所有用卷最小的。

注意！如果你卷用不完，那么你直接可以结束了。

那么现在我们所有卷都用完了，我们再来考虑不用卷，那么此时你会有两种操作：

- 我直接买一头不用卷的牛。

- 我把一头用卷买的牛换成正常价格买的牛，并且用卷买一头新的牛。

那么我们现在需要维护没有被买的牛，和被卷买的牛，维护换牛的操作。

由于我们对于同样数量的牛，我们肯定希望花的钱最少，这是显然的。

所以还需要维护的数据结构能够从小到大，这里很容易想到用到小根堆，我们用三个小根堆维护，一个维护没被买的牛不用卷卖的价格，一个维护没被买的牛用卷卖的价格
，一个维护用卷买的用卷和不用卷的差值。

然后每次比较上面的两个操作那个更有就选哪个。

时间复杂度就是一个小根堆的 $O(n\log n)$。

## Code

```
#include<iostream>
#include<iomanip>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<random>
#include<chrono>
#include<queue> 
using namespace std;
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
typedef long long LL;
typedef pair<LL,LL>PLL;
const int N=2e5+10;
priority_queue<LL,vector<PLL>,greater<PLL> >q1,q2,q3;
//q1 没选的 a,q2 选 b 的 a-b，q3 没选过的 b 
LL n,k,st[N];
LL a[N],b[N],t,at=0,ans=0;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>k>>t;
	for(LL i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		q3.push({b[i],i});
	}
	while(at+q3.top().first<=t&&k){
		at+=q3.top().first;
		st[q3.top().second]=1;
		ans++;
		k--;
		q3.pop();
	}
	if(ans==n||k){
		cout<<ans;
		return 0;
	}
	for(LL i=1;i<=n;i++){
		if(st[i])q2.push({a[i]-b[i],i});
		else q1.push({a[i],i});
	}
	while(1){
		LL id1,t1,id3,t3,f=0;
		LL id2=q2.top().second,t2=q2.top().first;
		while(st[q1.top().second]&&q1.size())q1.pop();
		while(st[q3.top().second]&&q3.size())q3.pop();
		id1=q1.top().second,t1=q1.top().first;
		id3=q3.top().second,t3=q3.top().first;	
		if(t2+t3+at<=t&&at+t1<=t){
			if(t2+t3<t1){
				q2.pop();
				q3.pop();
				q2.push({a[id3]-b[id3],id3});
				st[id3]=1;
				ans++;
				at+=t2+t3;
				f=1;
			}
			else{
				q1.pop();
				st[id1]=1;
				ans++;
				at+=t1;
				f=1;
			}
		}
		else if(t2+t3+at<=t){
			q2.pop();
			q3.pop();
			q2.push({a[id3]-b[id3],id3});
			st[id3]=1;
			ans++;
			at+=t2+t3;
			f=1;
		}
		else if(at+t1<=t){
			q1.pop();
			st[id1]=1;
			ans++;
			at+=t1;
			f=1;
		}
		if(!f||ans==n)break;
		//cout<<ans<<'\n';
	}
	cout<<ans;
	return 0;
}
```

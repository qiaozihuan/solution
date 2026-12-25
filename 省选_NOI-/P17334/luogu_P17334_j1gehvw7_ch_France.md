[点击此处食用更佳。](https://www.luogu.com.cn/article/j1gehvw7)

## 题意转化：

给定数组 $a_1,a_2,\cdots,a_n$。对于一个 $1$ 至 $n$ 的排列 $p$，将其看成一个环，每条边连接相邻的两个元素（首尾相连）。一条边 $(u,v)$ 的代价为区间 $[\min(u,v),\max(u,v)]$ 上所有 $a_j$ 的和。要求最小化所有边的代价之和。

## 核心转化：

定义前缀和：
$$S_i=\sum\limits_{k=1}^{i} a_k$$
其中：$S_0=0$。

考虑排列为恒等数列 $1,2,\cdots,n$ 的环。它的边为：
$$(1,2),(2,3),\cdots,(n-1,n),(n,1)$$
相邻边 $(i,i+1)$ 的代价为 $a_i+a_{i+1}$，大边 $(n,1)$ 的代价为 $\sum a_i=S_n$。

因此恒等排列的总代价为：
$$\sum\limits_{i=1}^{n-1} (a_i+a_{i+1})+S_n=2 \sum a_i-a_1-a_n+S_n=3 \sum a_i-a_1-a_n$$
我们把这个值作为基准。

接下来，如果我们“跳过”某些连续的点。例如，我们直接从 $u$ 走到 $v$（$u < v$），相比逐点走会减少一些点的覆盖次数，从而产生节省。可以证明，最优的跳跃方案等价于在数组：
$$c_i=S_i+S_{i-1}$$
的内部 $c_2,c_3,\cdots,c_{n-1}$ 上选取若干不相交的下降段，节省量就是这些下降段的差值之和。

设这个最大节省量为 $P$，则答案为：
$$Ans=3 \sum a_i-a_1-a_n-P$$

## 求最大下降利润：

将 $-c_i$ 看作价格，我们要在 $i=2,3,4,\cdots,n-1$ 上进行任意多次交易使得利益最大，这可以使用反悔贪心，具体实现如下：

- 维护一个小根堆，存放当前遇到过的最低价格。
- 遍历每个价格 $-c_i$。
- 如果堆非空且堆顶价格小于当前价格，则可以进行一次交易，累加差值 $-c_i-q.top()$，然后弹出堆顶，并将当前价格插入堆中。
- 否则直接将当前价格插入堆中。

最终得到的利润就是 $P$。

## 时间复杂度：

总时间复杂度为：$O(\sum n \log n)$。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
void print(__int128 x){
	if(x==0){
		cout<<"0"<<endl;
		return;
	}
	if(x<0){
		x=-x;
		cout<<"-";
	}
	string s;
	while(x>0){
		s.push_back('0'+(x%10));
		x/=10;
	}
	reverse(s.begin(),s.end());
	cout<<s<<endl;
}
int t,n,a[1000010],s[1000010],c[1000010];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>t;
	while(t--){
		cin>>n;
		for(int i=1;i<=n;i++){
			cin>>a[i];
		}
		if(n==1){
			cout<<a[1]<<endl;
			continue;
		}
		if(n==2){
			cout<<2*(a[1]+a[2])<<endl;
			continue;
		}
		for(int i=1;i<=n;i++){
			s[i]=s[i-1]+a[i];
		}
		for(int i=1;i<=n;i++){
			c[i]=s[i]+s[i-1];
		}
		__int128 tot=0;
		for(int i=1;i<=n;i++){
			tot+=s[i];
		}
		tot*=2;
		__int128 sum=0;
		for(int i=1;i<=n;i++){
			sum+=c[i];
		}
		__int128 ans=0;
		priority_queue<int,vector<int>,greater<int> > q;
		for(int i=2;i<n;i++){
			q.push(-c[i]);
			if(q.top()<-c[i]){
				ans+=(__int128)(-c[i])-(__int128)q.top();
				q.pop();
				q.push(-c[i]);
			}
		}
		print(tot-sum-(__int128)c[1]+(__int128)c[n]-ans);
	}
	return 0;
}
```

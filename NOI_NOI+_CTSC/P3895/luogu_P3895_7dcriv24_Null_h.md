## 前言

怎么都在排序啊，来个优先队列。

## 思路

很难不发现一个贪心：

对于某一天，维护所有兔子下一个会被捕食的时刻，那么这个时刻越偏后越优（至少不劣），感性理解一下：考虑下一次换掉这只兔子的时间范围是当前时刻到下个被捕食时刻的区间，那么该时刻大的显然完全包含时刻小的，这样满足尽可能最小化每天更换次数。

也就是说我们现在可以得知每个时刻每只兔子的优劣，同时上一个时刻会继承一个已经选择的兔子集合，我们要使用至多 $k$ 次交换，将集合外的与集合内交换使得这个集合尽可能优。

所以需要动态维护集合内的最小元素与集合外的最大元素（这里的大小实际上指的是下个被捕食时刻的大小）。显然使用优先队列，但是这个东西是没法带修的，那么使用延迟删除，每次权值有更新的时候重新加入，弹出时判断是否为最新值。

具体而言，需要对集合内的维护一个小根堆，集合外的维护一个大根堆，如果答案中有会被吃掉的就无解。

Tip：其实大根堆直接加入不删除也是正确的，为求对称性还是写了一下。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=810;
bool is[N][N],in[N];
int nxt[N][N],ans[N][N];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q1;
priority_queue<pair<int,int>> q2;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,m,k,l;
	cin>>n>>m>>k>>l;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char c;
			cin>>c;
			is[i][j]=c-'0';
		}
	}
	for(int i=1;i<=n;i++){
		int lst=m+1;
		for(int j=m;j>=1;j--){
			if(!is[i][j]){
				lst=j;
			}
			nxt[i][j]=lst;
		}
		q2.push({nxt[i][1],i});
	}
	for(int i=1;i<=k;i++){
		q1.push(q2.top());
		ans[1][i]=q2.top().second;
		in[q2.top().second]=1;
		q2.pop();
	}
	if(q1.top().first==1){
		cout<<-1;
		return 0;
	}
	for(int i=2;i<=m;i++){
		for(int j=1;j<=n;j++){
			if(nxt[j][i]!=nxt[j][i-1]){
				if(in[j]){
					q1.push({nxt[j][i],j});
				}else{
					q2.push({nxt[j][i],j});
				}
			}
		}
		for(int j=1;j<=l;j++){
			while(nxt[q1.top().second][i]!=q1.top().first)q1.pop();
			while(nxt[q2.top().second][i]!=q2.top().first)q2.pop();
			auto x1=q1.top(),x2=q2.top();
			if(x2.first>x1.first){
				q1.pop();
				q2.pop();
				in[x2.second]=1;
				in[x1.second]=0;
				q1.push(x2);
				q2.push(x1);
			}else{
				break;
			}
		}
		int cnt=0;
		for(int j=1;j<=n;j++){
			if(in[j]){
				ans[i][++cnt]=j;
				if(!is[j][i]){
					cout<<-1;
					return 0;
				}
			//	cout<<j<<' ';
			}
		}
		//cout<<'\n';
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=k;j++){
			cout<<ans[i][j]<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```

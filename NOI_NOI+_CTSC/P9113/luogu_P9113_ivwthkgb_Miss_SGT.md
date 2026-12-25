令 $sum$ 为选定工人能力值的和，则工人 $i$ 可以选中当且仅当 $\frac{Q_i}{sum}\times W \ge S_i$，移项得 $\frac{W}{sum} \ge \frac{S_i}{Q_i}$。

所以当我们将工人按 $\frac{S}{Q}$ 从小到大排序后，固定 $\max \frac{S}{Q}$，可以选的工人得集合是一个前缀，且对于 $sum$ 有一个上界。枚举这个前缀，$sum$ 肯定越小越好，则一定是取前缀内 $Q$ 最小的几个，使用线段树二分就已经可以通过了。

注意到答案不大，可以双指针，需要动态维护 $Q$ 前 $ans$ 小的 $Q$ 的和。用两个堆分别维护即可。

很烦人的是，题目需要在个数最多的情况下花费最小。显然对于 $i$ 有 $W \ge \frac{S_i\times sum}{Q_i}$，所以花费为右边一坨的最大值。因为我们已经确定了可能成为答案的几个前缀，对于每个前缀 $sum$ 是固定的，而 $\frac{S}{Q}$ 的最大值一定是前缀的末尾，则直接取最小值即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
#define ll long long
int n,ans,id;
ll W,sum,sumi;
struct node{
	int x,y,i;
	inline bool operator<(node b)const{return x*b.y<b.x*y;}
}a[N];
inline bool cmp(node x,node y){return x.y<y.y;}
priority_queue<int> h1;
priority_queue<int,vector<int>,greater<int> >h2;
int main(){
	read(n),read(W);
	for(int i=1;i<=n;++i) read(a[i].x),read(a[i].y),a[i].i=i;
	sort(a+1,a+n+1);
	for(int i=1;i<=n;++i){
		if(!h1.empty()&&h1.top()>a[i].y){
			h2.push(h1.top()),sum-=h1.top(),h1.pop();
			h1.push(a[i].y),sum+=a[i].y;
		}else h2.push(a[i].y);
		if(W*a[i].y>=sum*a[i].x){
			if(sumi*a[id].x*a[i].y>sum*a[i].x*a[id].y) id=i,sumi=sum;
		}
		while(ans<i&&W*a[i].y>=(sum+h2.top())*a[i].x){
			++ans;
			id=i;
			sum+=h2.top();sumi=sum;
			h1.push(h2.top()),h2.pop();
		}
	}
	print(ans),pc('\n');
	sort(a+1,a+id+1,cmp);
	for(int i=1;i<=ans;++i) print(a[i].i),pc('\n');
	flush();
	return 0;
}
```

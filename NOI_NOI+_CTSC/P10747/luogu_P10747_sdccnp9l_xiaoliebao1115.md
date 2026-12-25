水紫石锤。

首先要读对题目，我读错的不太一样，给 $p_i$ 元钱，他会**让一个人**取消仇恨，还要注意的是每户人家只会有**一次**操作，还有题目求的是最多盗窃多少户人家，而不是能获得最多的钱数。我这个小傻子读错的有亿点多。

如果我用 $p_j$ 抵消 $m_i$ 那么贡献是 $m_i-p_j$，如果反着来就是 $m_j-p_i$，那么我们肯定取贡献较大的选。因为获得更多的钱，有利于偷更多的人。

所以移项之后就是 $m_j+p_j\le m_i+p_i$，我们按照 $m_i+p_i$ 的大小从小到大排序即可，那么一定是靠后的被靠前的取消仇恨。

然后我们用二分就可以求得答案，二分偷几个人，假设偷了 $x$ 个人。然后枚举一个分界点，从分界点后去偷，分界点前去取消仇恨。

那么我们在分界点前选择最小的 $x$ 个 $p_i$，后面选最大的 $x$ 个 $m_i$ 就行了，可以用堆维护。

代码还是放一下吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int nn=1e5+5,mzhxi=1e15;
int n,ans,a[nn];
struct node{
	int m,p;
};
node x[nn];
inline bool cmp(node l1,node l2){
	return l1.m+l1.p<l2.m+l2.p;
}
inline bool check(int k){
	priority_queue<int> q;
	int s=0;
	for(int i=1;i<=n;i++){
		if(q.size()<k){
			q.push(x[i].p);
			s+=x[i].p;
		}
		else if(q.top()>x[i].p){
			s-=q.top();
			q.pop();
			q.push(x[i].p);
			s+=x[i].p;
		}
		a[i]=s;
		if(q.size()<k) a[i]=mzhxi;
	}
	s=0;
	while(!q.empty()) q.pop();
	for(int i=n;i>=1;i--){
		if(q.size()<k){
			q.push(-x[i].m);
			s+=x[i].m;
		}
		else if(-q.top()<x[i].m){
			s-=(-q.top());
			q.pop();
			q.push(-x[i].m);
			s+=x[i].m;
		}
		if(q.size()==k){
			if(s>=a[i-1]&&i>=2) return 1;
		}
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>x[i].m;
	for(int i=1;i<=n;i++) cin>>x[i].p;
	sort(x+1,x+n+1,cmp);
	int l=1,r=n/2;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)) l=mid+1,ans=mid;
		else r=mid-1;
	}
	cout<<ans<<endl;
	return 0;
}
```
最优解第三，未加快读。

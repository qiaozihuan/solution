很好的贪心题目。

首先考虑两个人 $i,j$。如果你偷了 $i$ 的钱，去找 $j$ 赎罪，那么赚的钱是 $m_i-p_j$。如果调换顺序，那么就能赚到 $m_j-p_i$。

当偷 $i$ 不劣时有 $m_i-p_j \ge m_j-p_i$，移项则有 $m_i+p_i \ge m_j+p_j$。

这启示了我们将所有人按 $m+p$ 升序排序，这样**一定存在一个分界点**，分界点之前的人不会被偷，分界点之后的人不会被给钱。

显然答案具有单调性，那么我们二分答案 $k$，用堆对于原序列的每个**后缀**维护前 $k$ 大 $m$ 的和，对每个**前缀**维护前 $k$ 小 $p$ 的和，之后枚举分界点，如果存在一个分界点使得偷的钱不比送的钱少，那么答案 $k$ 合法。

二分的下界为 $0$，上界为 $\lfloor\frac{n}{2}\rfloor$，单次 check 的复杂度为 $O(n \log n)$，因此总复杂度为 $O(n \log ^2 n)$，可以通过此题。

下面是~~几乎是最劣解~~的代码：


```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=1e5+6;
struct node{
	int m,p;
	bool operator < (const node &b) const{
		return m+p<b.m+b.p; 
	}
}f[N];
int n,a[N],b[N];
//a[i]:后缀i个人能偷的钱 b[i]：前缀i个人需要花的钱 
bool check(int k){
	priority_queue<int,vector<int>,greater<int> > qa;
	priority_queue<int> qb;
	int now=0;
	for(int i=n;i>=1;--i){
		qa.push(f[i].m); now+=f[i].m;
		if(qa.size()>k) {
			now-=qa.top(); qa.pop();
		}
		a[i]=now;
	}	
	now=0;
	for(int i=1;i<=n;++i){
		qb.push(f[i].p); now+=f[i].p;
		if(qb.size()>k) {
			now-=qb.top(); qb.pop();
		}
		b[i]=now;
	}
	for(int i=k;i+k<=n;++i){ //枚举分界点 
		if(b[i]<=a[i+1]) return true;
	}
	return false;
}

signed main(){
	cin>>n;
	for(int i=1;i<=n;++i) cin>>f[i].m;
	for(int i=1;i<=n;++i) cin>>f[i].p;
	sort(f+1,f+n+1);
	int L=1,R=n/2,ans=0;
	while(L<=R){
		int mid=(L+R>>1);
		if(check(mid)) L=mid+1,ans=mid;
		else R=mid-1;
	}
	cout<<ans;
	return 0;
}

```

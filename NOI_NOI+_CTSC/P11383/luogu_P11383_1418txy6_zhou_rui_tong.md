## 题目大意
构造一种方案，满足以下两要求，其中 $A,B$ 是两人得到的集合。

$\sum_{i \in A} a_i \ge \sum_{i \in B} a_i - \min_{i \in B} a_i$。

$\sum_{i \in B} b_i \ge \sum_{i \in A} b_i - \min_{i \in A} b_i$。

## 分析
考虑对于所有 $i$ 都有 $a_i=b_i$ 情况。

将 $a_i$ 从大到小排序，新加入的放到当前和较小的那一个。可以证明，如此构造出来，各自减去最小的都小于对方。

对于所有情况。

将 $a_i$ 排序同样的算法，同时记录 $b_i$ 的和，将和更大的给第二位，按照之前的算法 $a_i$ 已经满足要求，而第二人拿到了自己看来总和更大的，一定比总和更小的再减去一个数大。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,x,y,h,l;
bool p[500005]; 
struct qq{
	ll a,b,i;
}a[500005];
bool cmp(qq a,qq b){
	return a.a>b.a;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].a;
		a[i].i=i;
	}
	for(int i=1;i<=n;i++)cin>>a[i].b;
	sort(a+1,a+n+1,cmp);
	for(int i=1;i<=n;i++){
		if(x<=y){
			x=x+a[i].a;
			h=h+a[i].b;
		}
		else{
			y=y+a[i].a;
			l=l+a[i].b;
			p[a[i].i]=1;
		}
	}
	for(int i=1;i<=n;i++)cout<<(p[i]^(h>l))<<" ";
	return 0;
} 

```

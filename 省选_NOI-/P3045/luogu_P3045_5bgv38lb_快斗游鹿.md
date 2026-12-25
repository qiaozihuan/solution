## 思路

首先，肯定要优先选价格小的牛，所以应当先把 $c_i$ 前 $k$ 小的牛加入答案。如果这期间需要的总价格已经超过 $m$，就直接输出，因为肯定不会有更优的策略。

然后再考虑其他的牛。每头牛有两种选择，一种是不用优惠券，直接买，还有一种是，将前面用在其他牛身上的优惠券撤回，用在自己身上。那么第一种选择总价格会加上 $p_i$，第二种则会加上 $c_i+rest$ 其中 $rest$ 是以前使用优惠券的牛的 $p_i-c_i$ 的最小值，因为撤回省的钱数最少的优惠券肯定最优。如果哪种选择都无法满足钱数限制，就直接输出。

如何维护呢？用三个优先队列分别维护 $p_i,c_i,p_i-c_i$ 就好了。需要注意的是要记录每头牛是否已经被买了，否则可能会出现重复购买的情况。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define mk make_pair
using namespace std;
const int N=5e4+5;
struct Node{
	int c,p;
}e[N];
int n,k,m,wei,cnt,ans;
bool flag[N];
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >qb,qc;
priority_queue<int,vector<int>,greater<int> >qa;
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
bool cmp(Node xxx,Node yyy){
	return xxx.c<yyy.c;
}
signed main(){
	n=read();k=read();m=read();
	for(int i=1;i<=n;i++)e[i].p=read(),e[i].c=read();
	sort(e+1,e+1+n,cmp);
	for(int i=1;i<=k;i++){
		wei+=e[i].c;
		if(wei>m){
			cout<<i-1;return 0;
		}
		qa.push(e[i].p-e[i].c);
	}
	ans=k;
	for(int i=k+1;i<=n;i++){
		qb.push(mk(e[i].p,i));
		qc.push(mk(e[i].c,i));
	}
	for(int i=k+1;i<=n;i++){
		while(flag[qb.top().second])qb.pop();
		while(flag[qc.top().second])qc.pop(); 
		int costb=qb.top().first;
		int costc=qc.top().first;
		if(costb<=costc+qa.top()){//用不着优惠券也能买 
			wei+=costb;ans++;
			flag[qb.top().second]=1;
			qb.pop();
		}
		else{//得用优惠券 
			qa.push(e[qc.top().second].p-e[qc.top().second].c);
			wei=wei+costc+qa.top();
			flag[qc.top().second]=1;
			qa.pop();qc.pop();
		}
		if(wei>m){
			cout<<i-1;return 0;
		}
	}
	cout<<n;
	return 0;
}
```

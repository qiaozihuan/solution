# P9910 Dizalo

不难分析出，答案为对于所有后缀最小值的位置，前面比其大的数的个数之和，利用单调栈，可以做到 $\mathcal O(nq)$。

---

首先考虑一个值什么时候成为后缀最小值，我们发现，只有当它后面比它小的数全部删除，并且自己没有被删除的时候，它是后缀最小值，于是我们发现一个值是后缀最小值的**时间是一个区间**！

假设此时后缀最小值的集合为 $S$，即 $\sum_{j\in S,i\in U}[a_i>a_j\land i<j]$。

这是一个二维数点问题，可以用数套树 $\mathcal O(q\log^2n)$ 解决。

因为 $\forall i>j,j\in S,a_i>a_j$，所以原式等于 $\sum_{j\in S}[a_i>a_j]-[i>j]$，直接树状数组就可以了。复杂度 $\mathcal O((q+n)\log n)$。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef pair<int,int> pa;
const int NN=1e5+5,INF=0x3f3f3f3f;
int n,q,a[NN],x[NN],t[NN],bt[NN];
int _max(int a,int b){return max(a,b);}
int _add(int a,int b){return a+b;}
struct Bit{
	int bitr[NN],init;
	std::function<int(int,int)> f;
	void Init(int x){
		init=x;
		for(int i=1;i<=n;i++)bitr[i]=x;
	}
	void Add(int x,int v){
		if(x==0)return;
		for(;x<=n;x+=x&-x)bitr[x]=f(bitr[x],v);
		return;
	} 
	int Ask(int x){
		int sum=init;
		for(;x;x-=x&-x)sum=f(sum,bitr[x]);
		return sum;
	}
}Sa,Sid,alla,allid,tim;
vector<pa> ad[NN];
signed main(){
	Sid.f=alla.f=allid.f=Sa.f=_add;
	tim.f=_max;
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i],t[i]=q;
	for(int i=1;i<=q;i++)cin>>x[i],t[x[i]]=i-1;
	tim.Init(-INF);
	for(int i=n;i>=1;i--){
		bt[i]=max(0ll,tim.Ask(a[i])+1);
		tim.Add(a[i],t[i]);
		if(bt[i]<=t[i]){
			ad[bt[i]].push_back({i,1});
			ad[t[i]+1].push_back({i,-1});
		}
	}
	for(int i=1;i<=n;i++)alla.Add(n-a[i]+1,1),allid.Add(n-i+1,1);
	for(int i=0,sum=0;i<=q;i++){
		if(x[i]){
			sum-=Sa.Ask(a[x[i]]-1)-Sid.Ask(x[i]-1);
			alla.Add(n-a[x[i]]+1,-1);allid.Add(n-x[i]+1,-1);
		}
		for(pa o:ad[i]){
			int id=o.first,op=o.second;
			if(op==1){
				sum+=alla.Ask(n-a[id])-allid.Ask(n-id);
				Sa.Add(a[id],1);Sid.Add(id,1);
			}else{
				sum-=alla.Ask(n-a[id])-allid.Ask(n-id);
				Sa.Add(a[id],-1);Sid.Add(id,-1);
			}
		}
		cout<<sum+n-i<<" ";
	}
	
	return 0;
}
```

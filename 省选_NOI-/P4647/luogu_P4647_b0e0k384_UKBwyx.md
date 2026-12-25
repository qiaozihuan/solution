[[IOI2007] sails 船帆](https://www.luogu.com.cn/problem/P4647)

> 怎么大家写的都是线段树/平衡树/树状数组，一个线性求凸包不就可以搞定了吗...

提供一个 $\mathcal O(n)$ 的二维凸包做法。

考虑按 $h$ 从大往小考虑。

发现最理想的情况是每一层尽可能接近平均数，但是有的前缀会有限制。

于是考虑刻画限制，可以刻画成一个二维凸包的形式，然后就做完了。

总时间复杂度为 $\mathcal O(n)$，由于线性的常数再大也应该比 $\mathcal O(n\log n)$ 快一点，在没有特意卡常和精细实现的情况下都能跑到最优解（178ms），吊打一众线段树/平衡树/树状数组写法（码量也是最小的）。

`Code:`

```cpp
#include<bits/stdc++.h>
#define pii pair<long long,long long>
#define mp make_pair
#define pb push_back
using namespace std;
int n,h,k;
long long a[100005],ans;
vector<pii>b;
long long f(long long x,long long y){
	long long t1=y/x,t2=y%x;
	return t1*(t1-1)/2*(x-t2)+(t1+1)*t1/2*t2;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>h>>k;
		a[h]++;
		a[h-k]--;
	}
	long long cur=0;
	int st=-1;
	for(int i=100000;i>=1;i--){
		a[i-1]+=a[i];
		cur+=a[i];
		if(st==-1)if(a[i])st=i;
		if(st!=-1)b.pb(mp(st-i+1,cur));
	}
	vector<pii>v;
	v.pb(mp(0,0));
	for(int i=0;i<b.size();i++){
		while(v.size()>1){
			pii t=v[v.size()-1],t1=v[v.size()-2];
			if((t.second-t1.second)*(b[i].first-t1.first)>=(t.first-t1.first)*(b[i].second-t1.second))v.pop_back();
			else break;
		}
		v.pb(b[i]);
	}
	for(int i=0;i+1<v.size();i++){
		ans+=f(v[i+1].first-v[i].first,v[i+1].second-v[i].second);
	}
	cout<<ans;
    return 0;
}
```

## 声明：

本文无任何讽刺意味，只是觉得这样写比较好玩。

后面忘了。

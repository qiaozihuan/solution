令 $f_{i,j}$ 表示以 $i$ 结尾的，合并后大小为 $2^j$ 的块的左端点。该端点有可能不存在。当 $a_i\leq 30$ 时，直接 DP 求出 $f_{i,j}$。（显然有 $f_{i,j+1}=f_{f_{i,j}-1,j}$。）注意到非 $0$ 的 $f_{i,j}$ 的数量一定很少，于是直接以这些条件 DP 即可。

考虑没有值域限制的情况。直接开 map，用优先队列维护 DP 顺序即可。会超时。

我们注意到 $f_{i,j}$ 非 $0$ 的 $j$ 一定是连续的，并且左端点是 $a_i$，于是我们改用 vector 维护，不断添加可行的 $f$ 值。于是通过本题。

::::info[代码]

```cpp
#include<iostream>
#include<map>
#include<queue>
using namespace std;
const int N=1000050;
typedef pair<int,int> P;
int a[N],F[N],n,L[N],R[N];
vector<int>f[N];
int main(){
	cin>>n;
	priority_queue<P,vector<P>,greater<P> >q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		f[i].push_back(i);
		q.push({a[i],i});
		R[i]=a[i];
	}
	vector<P>v;
	while(q.size()){
		P p=q.top();
		R[p.second]=max(R[p.second],p.first);
		q.pop();
		int i=p.second,s=p.first;
//		if(f[i][s+1-a[i]])continue;
//		if(f[i][s-a[i]])continue;
		if(f[f[i][s-a[i]]-1].size()<=s-a[f[i][s-a[i]]-1])continue;
		f[i].push_back(f[f[i][s-a[i]]-1][s-a[f[i][s-a[i]]-1]]);
		q.push({s+1,i});
	}
	for(int i=1;i<=n;i++){
		F[i]=100000000;
		for(int s=a[i];s<=R[i];s++){
			if(f[i][s-a[i]])F[i]=min(F[i],F[f[i][s-a[i]]-1]+1);
		}
	}
	cout<<F[n];
}
```
::::

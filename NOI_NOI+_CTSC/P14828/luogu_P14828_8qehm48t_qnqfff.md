### 思路

首先对于一个数，我们可以用二分做到 $\log$ 次找到其位置，但是这太浪费了，我们发现每次二分时，我们可以让多个数一起二分，只需要让第 $i$ 个数询问 $2^{i-1}$ 次就可以区分了。

那么每次怎么找要一起二分的数呢，一开始我写了个按范围区间的长度从大大小排序，可以获得 $91$ 分，后面又尝试了各种排序，都无法获得更高的分数，最后写了个每次随机找，结果直接过了，牛的。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[410],l[410],r[410],mid[410],res[410],id[410];mt19937 rnd(time(0));
int main(){
	cin>>n;for(int i=1;i<=n;i++) l[i]=1,r[i]=res[i]=n,id[i]=i;
	for(;;){
		shuffle(id+1,id+1+n,rnd);vector<array<int,2>>Q;vector<int>A;
		for(int i=1;i<=n;i++) if(l[id[i]]<=r[id[i]]){
			mid[id[i]]=(l[id[i]]+r[id[i]]>>1);
			if((1ll<<A.size())*(mid[id[i]]-l[id[i]]+1)+Q.size()<=20*n){
				for(int j=l[id[i]];j<=mid[id[i]];j++) for(int k=1;k<=(1<<A.size());k++) Q.push_back({j,id[i]});
				A.push_back(id[i]);
			}
		}if(Q.empty()) break;cout<<"? "<<Q.size()<<' ';for(auto i:Q) cout<<i[0]<<' '<<i[1]<<' ';cout<<endl;
		int cnt;cin>>cnt;for(int i=0;i<A.size();i++) if(cnt>>i&1) res[A[i]]=mid[A[i]],r[A[i]]=mid[A[i]]-1;else l[A[i]]=mid[A[i]]+1;
	}for(int i=1;i<=n;i++) a[res[i]]=i;cout<<"! ";for(int i=1;i<=n;i++) cout<<a[i]<<' ';
	return 0;
}
```

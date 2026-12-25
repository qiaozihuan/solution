题目要求与 $n$ 个人交朋友，每个人可以在已经交了 $a_i$ 个朋友的情况下直接交，或者付出 $b_i$ 的代价交。

第一眼像是一个贪心，数据范围也像贪心，但是贪心策略有点难想。没关系，先看部分分，有 15 分的 $b_i$ 等于一，可以对 $a_i$ 从小到大排序，如果不能直接交朋友，就选当前 $a_i$ 最大的人付 1 点代价交朋友，知道可以与当前的人交朋友或选完所有人。

但是这里的 $b_i$ 是有大小的。思路类似，我们需要贪心的是一个选择的顺序，也就是我对原顺序进行一些修改，使得从 $1 \sim n$ 按照要求依次选取的代价最小。首先，$b_i$ 最大的那个人我们显然最不愿意付出代价与他交朋友，所以把他放在第一个大于 $a_i$ 的位置显然是最优的，但假如找不到这个位置了，我们就只好花费 $a_i$ 的代价，将他放在第一个大于等于 $1$ 的位置上。将 $b_i$ 作为第一关键字，$a_i$ 作为第二关键字从大到小进行排序，依次进行以上操作我们就可以得到最优的选择顺序以及需要花费的代价。

我们用 set 来记录还未被分配掉的位置，找到当前这个人所在的位置之后将其 erase 来进行维护即可，时间复杂度为 $O(n \log n)$，具体实现见代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,inf=0x3f3f3f3f;
int n,ans;
struct kk{
	int a,b;
	bool operator<(const kk &x)const{
		if(b==x.b)return a>x.a;
		return b>x.b;
	}
}a[N];
set<int> st;
set<int>::iterator it;
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&a[i].a,&a[i].b);
		st.insert(i);
	}
	sort(a+1,a+n+1);
	for(int i=1;i<=n;i++){
		it=st.lower_bound(a[i].a+1);
		if(it==st.end()){
			ans+=a[i].b;
			it=st.lower_bound(1);
			st.erase(it);
		}
		else st.erase(it);
	}
	printf("%d",ans);
	return 0;
}
```

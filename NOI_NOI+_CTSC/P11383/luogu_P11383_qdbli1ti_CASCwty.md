依旧模拟赛放题被创飞。严肃获得 $14$ 分的好成绩。

> 本题解存在大量思路是赛后老师讲的。

## sol

观察题目部分分发现有 $a_i=b_i$ 的 $40$ 分，不妨想想怎么做这个分。

考虑维护两个集合 $A,B$ 分别作为最后两个人的答案。这两个集合在题目中最重要关联的是最小值。那么我们不妨将 $a_i$ 从大到小排序，然后按大到小分配到 $A,B$ 里面去。

假如现在 $A$ 的元素和为 $S_A$ 而 $B$ 的为 $S_B$ 并且目前对 $x$ 进行插入操作。

此时我们发现：当 $S_A > S_B$ 的时候，目前的 $x$ 一定会放入 $B$ 中会更好，因为如果放入 $A$，此时删去 $A$ 最小元素 $x$ 之后 $S_A$ 仍然大于 $S_B$ 不符合题意。而且此时 $x$ 加入 $B$ 之后 $S_A<S_B+x$。

这样子就可以过掉 $a_i=b_i$ 了。

更重要的，集合 $A$ 和 $B$ 还拥有优良性质。对于 $a_i$ 而言，$A$ 无论分给哪个人都是合法的，$B$ 同样。理由如下：考虑最后一个放入的 $x$，不妨设此时 $S_A>S_B$ 则 $x$ 会放入 $B$。如果 $B$ 分给了第二个人，那么 $S_B<S_A$ 符合题意。如果 $B$ 分给了第一个人，$S_A<S_B+x$ 那么 $S_A$ 减掉最小值显然也会满足。

这时候对于剩余情况，我们只需要像 $a_i=b_i$ 先取出两个集合 $A,B$ 然后再分别求 $A,B$ 中 $b_i$ 的和 $s_A,s_B$。对于 $s_A,s_B$ 中较大值给第二个人，就能保证对于 $b_i$ 合法。

有点难理解，看代码吧。

## ac code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n;
const int N(5e5+5);
struct node{
	int a,b,id;
}p[N];
inline bool cmp(node a,node b){
	return a.a>b.a;
}
vector<int>A,B;
ll s1,s2,ns1,ns2;
#define pb push_back
int ans[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i(1);i<=n;++i) cin>>p[i].a;
	for(int i(1);i<=n;++i) cin>>p[i].b;
	for(int i(1);i<=n;++i) p[i].id=i;
	sort(p+1,p+n+1,cmp);
	for(int i(1);i<=n;++i){
		if(s1>s2){
			B.pb(p[i].id);
			s2+=p[i].a;
			ns2+=p[i].b;
		}else{
			A.pb(p[i].id);
			s1+=p[i].a;
			ns1+=p[i].b;
		}
	}
	if(ns1>ns2){
		for(auto i:A) ans[i]=1;
	}else for(auto i:B) ans[i]=1;
	for(int i(1);i<=n;++i) cout<<ans[i]<<" ";
	return 0;
}
```

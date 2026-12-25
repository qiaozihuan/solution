我们将划分后的两个集合称为 $A$ 和 $B$，题目要求这两个集合满足：
$$\sum_{i\in A}a_i \ge \sum_{i\in B}a_i-\min_{i\in B}a_i\\
\sum_{i\in B} b_i \ge \sum_{i \in A}b_i-\min_{i\in A}b_i
$$
初步观察：两式相加，发现存在一个构造使得有一条式子，右边不用减去 $\min$ 它也成立。

先去思考 $a_i=b_i$ 的特殊性质做法。

把物品按价值从大到小排序，哪个集合的价值小就分到哪个集合。归纳证明这个方案合法，设放入了 $A$ 集合，$A$ 集合的价值只会更大，因此 $A$ 不会嫉妒 $B$；而 $B$ 集合比抛弃当前物品的 $A$ 集合价值大，当前物品又是价值最小值，因此符合条件。

同时我们发现，这时构造的两个集合互不嫉妒，分到谁手里都一样，随便指定一个人分过去即可。

分到谁手里都一样？结合前面的观察，那对于整道题，就可以先按照 Bitek 的价值，按照特殊性质构造 $A$ 和 $B$ 两个集合。而对于 Bajtyna ，直接挑选他认为价值更大的哪个集合就行了。
::::info[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+10;
int n,mask;
struct node{ll a,b;int id;}c[N];
bool cmp(node x,node y){
	return x.b>y.b;
}
int ans[N];
ll suma,sumb,sA,sB;
int main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i].a;
	for(int i=1;i<=n;i++) cin>>c[i].b,c[i].id=i;
	sort(c+1,c+1+n,cmp);
	for(int i=1;i<=n;i++){
		if(suma<sumb) ans[c[i].id]=0,suma+=c[i].b;
		else ans[c[i].id]=1,sumb+=c[i].b;
	}
	for(int i=1;i<=n;i++)
	  if(ans[c[i].id]==0) sA+=c[i].a;
	  else sB+=c[i].a;
	if(sA<sB) mask=1;
	for(int i=1;i<=n;i++) cout<<(ans[i]^mask)<<" ";
	return 0;
}
```
::::

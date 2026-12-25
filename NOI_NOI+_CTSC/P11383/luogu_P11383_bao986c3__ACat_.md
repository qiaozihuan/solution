神秘脑电波题（很主观的考场难度：紫；可能对于某些人来说是绿（肯定不是我，我就是区））。

给出做法，可以看着做法思考一下为啥是对的：

令两个人的集合分别为 $A$ 和 $B$。

数对按 $a$ 进行从大到小排序，枚举一下，看看目前哪个集合小就把当前的数扔到哪个集合。

这样分好后，$A$ 和 $B$ 对于第一个条件就是合法的，交换 $A$ 和 $B$ 的角色依旧合法。

考虑如何让第二个条件合法，如果已经合法，不做任何事，如何不合法，就是 $\sum_{i\in A} b_i>\sum_{i\in B} b_i$，交换 $A$ 和 $B$ 的角色即可。

---

说一下原因：

对于第一个条件，总和比较大的集合作为 $A$ 肯定合法，小的那个呢？不妨设小的为 $A$ 集合，大的为 $B$ 集合。

$B$ 集合之所以大，是因为我刚刚把一个数扔进去 $B$ 集合了（会扔进去，就说明 $B$ 集合的总和是小于当时的 $A$），也就是 $B-\min_{i\in B} b_i$。

交换 $A$ 和 $B$ 的角色，条件一依旧合法也就变得很显然了。

那么我们就可以放心去满足条件二了。

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define pi pair<int,int>
#define lg(x) (31-__builtin_clz(x))
typedef long long ll;
using namespace std;
const int N=5e5+100;
int n;
int a[N],b[N];

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	vector<int> rk(n);
	iota(rk.begin(),rk.end(),1);
	sort(rk.begin(),rk.end(),[](int x,int y){
		return a[x]>a[y];
	});
	ll suma=0,sumb=0;
	vector<int> A,B;
	for(int i=0;i<n;i++){
		if(suma<sumb){
			A.push_back(rk[i]);
			suma+=a[rk[i]];
		}else{
			B.push_back(rk[i]);
			sumb+=a[rk[i]];
		}
	}
	suma=sumb=0;
	for(int it:A) suma+=b[it];
	for(int it:B) sumb+=b[it];
	if(sumb<suma){
		swap(sumb,suma);
		swap(A,B);
	}
	vector<int> ans(n);
	for(int it:B) ans[it-1]=1;
	for(int it:ans) cout<<it<<" "; 
	return 0;
}

```

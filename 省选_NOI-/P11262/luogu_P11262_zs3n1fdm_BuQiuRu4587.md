神秘做法，和别人聊天的时候想到的，最开始没太觉得对，结果写出来 A 了。

肯定是考虑哈希，具体怎么做呢？

首先定义一个常数 $B$，然后构造一个映射 $f(x)\in[1,B],(1\le x\le 10^9)$，然后 $a_i$ 赋值成 $f(a_i)$。

再构造一个映射 $g(x)\in[1,10^9],(1\le x\le B)$，把 $a_i$ 赋值成 $g(a_i)$。

我们令 $B$ 不是很大，记录 $g(i)-g(j)$ 两两的差，全部存到一个集合 $S$ 里面。

接下来考虑询问。

求出两个对应区间的 $a$ 的和，记为 $s1,s2$，然后如果 $s1-s2\in S,s1\not =s2$，我们就认为合法，否则必然不合法，这是显然的。

当然如果构造的不够好，我们显然不能区分出来两个不同的数字。所以我们使用随机化，将 $f,g$ 变成随机映射，然后我们多做几次，凭借数学直觉告诉我，估计做 $\log_B n$ 次就期望可以把所有数字两两区分了，所以就做这么写了一下，过了，时间复杂度为 $O(\log_B n(n+q+B^2))$，实际实现中 $B$ 取了 $100$。

但是我完全不会证明这为啥是对的，只能说是提供一种思路吧，如果有人会证明或者会卡这个做法欢迎找我讨论。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,m;
int a[100005];unordered_map<int,int> A;int tot;
ll sum[100005];
int l1[100005],l2[100005],r1[100005],r2[100005];
int ans[100005],t[100005];
mt19937 rd(time(NULL));
int to[105];
int ma[100005];
void solve(){
	for(int i=1;i<=100;i++){
		to[i]=rd()%1000000000;
	}
	unordered_map<ll,bool> vis;
	for(int i=1;i<=100;i++){
		for(int j=1;j<=100;j++){
			vis[to[i]-to[j]]=1;
		}
	}
	for(int i=1;i<=tot;i++) ma[i]=0;
	for(int i=1;i<=n;i++){
		if(!ma[a[i]]){
			ma[a[i]]=rd()%100+1;
		}
		sum[i]=sum[i-1]+to[ma[a[i]]];
	}
	for(int i=1;i<=m;i++){
		ll s1=sum[r1[i]]-sum[l1[i]-1];
		ll s2=sum[r2[i]]-sum[l2[i]-1];
		if(vis[s1-s2]==0){
			ans[i]=0;
		}
		if(s1!=s2) t[i]=1;
	}
} 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(!A[a[i]]) A[a[i]]=++tot;
		a[i]=A[a[i]];
	}
	for(int i=1;i<=m;i++){
		ans[i]=1;
		cin>>l1[i]>>r1[i]>>l2[i]>>r2[i];
	}
	for(int i=1;i<=3;i++){
		solve();
	}
	for(int i=1;i<=m;i++){
		if(ans[i]&&t[i]){
			cout<<"DA\n";
		}
		else{
			cout<<"NE\n";
		}
	}
}
```

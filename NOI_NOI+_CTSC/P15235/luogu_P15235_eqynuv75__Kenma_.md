差分原序列，容易发现选偶数个数双射在差分序列上任意选数。

差分序列只有 $O(\log v)$ 个取值，且都形如 $2^k-1$，容易发现这些取值全部线性无关，那么我们只需要求差分序列中本质不同元素个数。

考察对于固定的 $k$，差分序列中出现 $2^k-1$ 当且仅当存在 $x\bmod 2^{k+1}=2^k-1$，容易 $O(1)$ 判断区间内是否存在这样的 $x$。

复杂度 $O(q\log v)$。

代码比我今年 noip T1 都短。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,l,r;
bool check(int l,int r,int a,int b){
	l+=a,r+=a;
	return (r-b)/a!=(l-b-1)/a;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>l>>r;
		if(l==r){
			cout<<0<<'\n';
			continue;
		}
		r--;
		int cnt=0;
		for(int i=0;i<=62;i++) if(check(l,r,1ll<<(i+1),(1ll<<i)-1)) cnt++;
		cout<<(1ll<<cnt)-1<<'\n';
	}
}
```

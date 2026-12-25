题意可以转化为：有 $n$ 个长度为 $m$ 的字符串，每个字符是 `A` 或 `B`。另外有 $n$ 个整数 $x_i$。我们要为每个字符串选一个符号，记为 $s_i$，它只能是 $+1$ 或 $-1$。

先定义 $c_i = m - 2x_i$。然后对于每一列 $j$，我们统计一个初始值：如果第 $i$ 个字符串的第 $j$ 位是 `B`，就加 $1$；如果是 `A`，就减 $1$。把所有 $i$ 加起来，得到 $q_j$。

当我们把第 $i$ 个字符串的符号从 $-1$ 翻成 $+1$（或者反过来）时，$q_j$ 会变化：如果第 $j$ 位是 `A`，那么 $q_j$ 会减少 $2s_i$；如果是 `B`，那么 $q_j$ 会增加 $2s_i$。同时，第一部分的值 $-\sum s_i c_i$ 也会变化。

我们想要最大化下面这个总收益：
- 第一部分：$-\sum_{i=1}^n s_i c_i$。
- 第二部分：所有列的绝对值和，即 $\sum_{j=1}^m |q_j|$。

总收益就是这两部分相加。

因为 $n$ 很小（通常不超过 $20$），我们可以直接枚举所有 $2^n$ 种符号选择。为了快一点，我们用格雷码的顺序枚举，这样相邻两种方案只差一个符号。每次只翻转一个 $s_i$，然后花 $O(m)$ 的时间更新所有 $q_j$ 和总收益。记录下让总收益最大的那种符号选择。

枚举结束后，我们就得到了最优的符号向量 $s$。接下来对每一列 $j$，计算最终值：
- 如果第 $i$ 个字符串的第 $j$ 位是 `A`，就加上 $s_i$；
- 如果是 `B`，就减去 $s_i$。
把所有 $i$ 加起来得到 $v_j$。

如果 $v_j \ge (n \bmod 2)$，这一列就输出 `A`，否则输出 `B`。这里 $n \bmod 2$ 就是 $n$ 除以 $2$ 的余数，当 $n$ 是奇数时是 $1$，偶数时是 $0$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n>>m;
	vector<ll> x(n),c(n);
	for(int i=0;i<n;i++){
		cin>>x[i];
		c[i]=m-2*x[i];
	}
	vector<string> a(n);
	for(int i=0;i<n;i++){
		cin>>a[i];
	}
	vector<int> s(n,-1);
	vector<ll> q(m,0);
	ll c0=0,s0=0;
	for(int i=0;i<n;i++){
		c0-=c[i];
		for(int j=0;j<m;j++){
			if(a[i][j]=='A'){
				q[j]--;
			}
			else{
				q[j]++;
			}
		}
	}
	for(int j=0;j<m;j++){
		s0+=abs(q[j]);
	}
	ll as=c0+s0;
	ull bt=0,lt=0;
	for(ull mk=1;mk<(1ULL<<n);mk++){
		ull g=mk^(mk>>1);
		ull d=g^lt;
		int k=__builtin_ctzll(d);
		c0-=2ll*s[k]*c[k];
		for(int j=0;j<m;j++){
			ll od=q[j];
			int v=(a[k][j]=='A'?1:-1);
			q[j]-=2ll*s[k]*v;
			s0+=abs(q[j])-abs(od);
		}
		s[k]=-s[k];
		if(c0+s0>as){
			as=c0+s0;
			bt=g;
		}
		lt=g;
	}
	for(int i=0;i<n;i++){
		if((bt>>i)&1){
			s[i]=1;
		}
		else{
			s[i]=-1;
		}
	}
	string rs(m,'A');
	for(int j=0;j<m;j++){
		ll v=0;
		for(int i=0;i<n;i++){
			if(a[i][j]=='A'){
				v+=s[i];
			}
			else{
				v-=s[i];
			}
		}
		if(v>=(n&1)){
			rs[j]='A';
		}
		else{
			rs[j]='B';
		}
	}
	cout<<rs<<'\n';
	return 0;
}
```
:::

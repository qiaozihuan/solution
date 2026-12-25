### 题意

给出一个长度为 $n$ 的序列 $a$，要求加入 $[1,k]$ 个整数使得其长度为 $m=n+r$ 并且满足 $(\sum_{i=1}^ma_i)^2=\sum_{i=1}^ma_i^2$，给出一组解或报告无解。

### 推导

首先我们知道

$$
(\sum_{i=1}^na_i)^2=\sum_{i=1}^na_i^2+2\sum_{1\le i<j\le n}a_ia_j
$$

所以我们只需要满足

$$
\sum_{1\le i<j\le n}a_ia_j=0
$$

即可。

记 $s=\sum_{i=1}^na_i,q=\sum_{i=1}^na_i^2$，则 $d=\frac{s^2-q}{2}=\sum_{1\le i<j\le n}a_ia_j$。

- 当 $k=1$ 时，我们尝试加入一个数 $x$，则需要满足 $d+xs=0$，显然当 $d=0$ 时取 $x=0$，否则取 $x=-\frac{d}{s}$，此时当 $s=0$ 时无解。
- 当 $k\ge2$ 时，我们尝试加入两个数 $x,y$，则需要满足 $d+(x+y)s+xy=0$，我们把 $x$ 作为主元，可得 $x=\frac{-d-sy}{s+y}$，我们令 $s+y=1$，则 $y=1-s$，代入即可解出 $x=-d-s(1-s)$。

### 代码

代码很短，不知道为什么有人觉得代码长。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int T,n,k;
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>T;
	for(int t=1;t<=T;t++)
	{
		cout<<"Case #"<<t<<": ";
		cin>>n>>k;
		ll s=0,q=0;
		for(int i=1,x;i<=n;i++)
			cin>>x,s+=x,q+=x*x;
		ll d=s*s-q;d/=2;
		if(k>=2) cout<<-s+1<<" "<<-d-s*(-s+1)<<"\n";
		else if(s!=0&&d%s==0) cout<<-d/s<<"\n";
		else if(d==0) cout<<"0\n";
		else cout<<"IMPOSSIBLE\n";
	}
	return 0;
}
```

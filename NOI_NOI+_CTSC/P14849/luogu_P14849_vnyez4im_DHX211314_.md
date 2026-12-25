upd 2026.7.9 修改了一处笔误。

我服了，减号打成加号虚空调试半小时。

## 思路
显然，对于 $L \le d + c <R$，我们可以用前缀作差处理，下文仅考虑上界 $R$。

我们可以构造 $a,b,c,d$ 满足 $a<b<c<d$。我们可以枚举 $a,b$，那么 $c \times d$ 的值为 $s=\lfloor \frac{X}{a \times b} \rfloor$，所以 $c$ 的值域就是 $[b+1,\lfloor \frac{\sqrt{4s+1}-1}{2} \rfloor ]$，下文记 $\lfloor \frac{\sqrt{4s+1}-1}{2} \rfloor$ 为 $m$。\
接下来，我们考虑任意两个值为雕像数，那么就有六种情况：
1. 若 $a + b < R$，则对于所有 $c \in [b+1,m]$，都贡献一种方案，总贡献为 $m - b$。
2. 对于 $a + c < R$，可以转化为 $c \le R - a - 1$，可以贡献 $\max(0,\min(m,R - a - 1)-b)$。
3. 对于 $b + c < R$，与上一种情况同理，贡献为 $\max(0,\min(m,R - b - 1)-b)$。
4. 对于 $a + d < R$，因为 $d = \lfloor \frac{s}{c} \rfloor$，所以我们需要找到最小的 $c$ 使得 $d \le R - a$，因此可以贡献 $\max(0,m + 1 - \max(b+1,\frac{s}{R - a - 1}))$。
5. 对于 $b + d < R$，与上一种情况同理，贡献为 $\max(0,m + 1 - \max(b+1,\frac{s}{R - b - 1}))$。
6. 对于最麻烦的 $c + d < R$，我们发现 $c+d$ 满足单调性并且 $c < d$，所以我们可以通过二分解决。

我们将上述所有情况的贡献相加就可以得到答案，因为两种雕像数可以互换、糖果数也可以互换，所以答案要记得乘四。

时间复杂度：$O(\sqrt{X} \log X)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int solve(int x,int z){
	int sum=0,p;
	for(int a=1;a*(a+1)*(a+2)*(a+3)<=x;a++){
		for(int b=a+1;a*b*(b+1)*(b+2)<=x;b++){
			int s=x/(a*b),m=sqrt(s);
			while(m*(m+1)<=s) m++;
			m--;
			if(m<=b)continue;
			if(a+b<z) sum=(sum+m-b)%mod;//a+b
			p=min(m,z-1-a);
			if(p>=b+1) sum=(sum+p-b)%mod;//a+c
			p=min(m,z-1-b);
			if(p>=b+1) sum=(sum+p-b)%mod;//b+c
			if(a<z-1){//a+d
				p=max(s/(z-1-a),b+1);
				p+=(s/p+a>z-1);
				if(p<=m) sum=(sum+m-p+1)%mod;
			}
			if(b<z-1){//b+d
				p=max(b+1,s/(z-1-b));
				p+=(s/p+b>z-1);
				if(p<=m) sum=(sum+m-p+1)%mod;
			}
			int l=b+1,r=m,pos=m+1;
			while(l<=r){//c+d
				int mid=(l+r)/2,d=s/mid;
				if(mid+d<z) pos=mid,r=mid-1;
				else l=mid+1;
			}
			if(pos<=m) sum=(sum+m-pos+1)%mod;
		}
	}
	return sum*4%mod;
}
int x,l,r;
signed main(){
	cin >> x >> l >> r;
	int ans=(solve(x,r)-solve(x,l)+mod)%mod;
	cout << ans << '\n';
	return 0;
}

```

:::

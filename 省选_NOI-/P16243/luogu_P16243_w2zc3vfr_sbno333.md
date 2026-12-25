先浅浅刻画一下。

每次相当于选择一个数，给它丢到最前面。

考虑构造最优方案，我们先不妨设最终序列是 $p_i=i$，然后原始序列就变成了乱序。

考虑从 $n$ 到 $1$ 依次提取，我们的方案是 $n$ 次。

但是很明显这样太多。

继续考虑某些数其实不需要动。

因为每次相当于把后面的数扔到前面，所以 $x$ 开头的后缀在 $x$ 每动前，每次操作后都是操作前的子序列。

如果不操作 $x$，那么要求后面的序列存在子序列是 $x+1\sim n$。

否则必须操作。

发现这样就是对的，每次找到最小的 $x$ 满足序列存在 $x\sim n$ 子序列，然后操作 $x-1$，子序列长度恰好加一，必须操作的数恰好减一，这也是能减少的最大值，因为一次就操作一个数。

于是最优操作我们会构造了。

考虑刻画。

每次我们为了最优，必须让必须操作的数恰好减一，那么如果此时取 $x-2$ 和更小，我们并不能达成这一点。

于是我们每次能操作的数确定！

考虑一个数没必要多次操作，我们如果发现多次操作，直接报告 $0$ 即可。

否则我们考虑操作的数在原序列的位置，当第一个操作的数确定，别的操作的数都确定了。

枚举操作的第一个数的值，我们需要满足上面的要求，假设是 $x$，那么 $x\sim n$ 不能形成子序列，但是 $x+1\sim n$ 能形成，我们简单减以下就好。

具体的，强制要求 $x\sim n$ 形成子序列，设 $u$ 个位置每被填，那么方案就是 $C_u^{n-x+1}$，然后乘上剩余每确定的数个数的阶乘即可。

当然，因为 $x$ 被确定，$x\sim n$ 子序列个数就变成 $C_v^{n-x}$，$v$ 是 $x$ 后面没确定的位置个数。

然后一个小点是每次操作的数对应原序列的位置。

考虑第 $i$ 次操作 $x$，那么先让 $x$ 减去 $i-1$ 得到不算上添加的，操作的位置。

然后就是找到一个没操作的位置，满足这个前面总共有 $x$ 个还没被操作的位置，树状数组套二分即可（因为时限较宽，如果较紧，需要树状数组上倍增）。

复杂度 $O(n\log^2 n+n\log V)$，因为时限宽，所以实现并不精细。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;

int n;
struct szsz{
	int f[500009];
	int lowbit(int t){
		return t&(-t);
	}
	void cl(){
		for(int i=1;i<=n;i++){
			f[i]=0;
		}
	}
	void pls(int t,int k){
		while(t<=n){
			f[t]+=k;
			t+=lowbit(t);
		}
	}
	int query(int t){
		int ans;
		ans=0;
		while(t){
			ans+=f[t];
			t-=lowbit(t);
		}
		return ans;
	}
}f;
int a[500009]; 
int jc[500009];
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int c(int n,int m){
	if(m<0||m>n){
		return 0;
	}
	return jc[n]*ksm(jc[m],mod-2)%mod*ksm(jc[n-m],mod-2)%mod;
}
void _main(){
	int m;
	cin>>n>>m;
	f.cl();
	for(int i=1;i<=n;i++){
		f.pls(i,1);
	}
	for(int i=1;i<=m;i++){
		cin>>a[i];
		a[i]-=(i-1);
	}
	for(int i=1;i<=m;i++){
		if(a[i]<=0){
			cout<<0<<endl;
			return;
		}
		int l,r;
		l=1,r=n;
		while(l<r){
			int mid;
			mid=l+r;
			mid>>=1;
			if(f.query(mid)<a[i]){
				l=mid+1;
			}else{
				r=mid;
			}
		}
		f.pls(l,-1);
	}
	int x,y;
	x=n-m;
	y=0;
	
	for(int i=a[1]+1;i<=n;i++){
		if(f.query(i)-f.query(i-1)==1){
			y++;
		}
	}
	int ans;
	ans=0; 
	for(int i=n-1;i>=m;i--){
		ans+=(c(x,n-i)-c(y,n-i)+mod)%mod*jc[x-n+i]%mod;
		ans%=mod;
	}
	cout<<ans<<endl;
}
signed main(){
	jc[0]=1;
	for(int i=1;i<=500000;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```

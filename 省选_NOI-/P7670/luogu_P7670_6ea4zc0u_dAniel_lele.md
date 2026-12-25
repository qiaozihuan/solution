记 $0,1,?$ 各有 $x,y,z$ 个。

枚举每个 $?$ 是 $0$ 还是 $1$，然后暴力将所有对应位置的值加起来，这样做是 $O(2^z)$ 的。

钦定每个位置大于等于 $0$ 或 $1$，算出对应的和，使用高维后缀和可以做到 $O(L2^L)$。在此之后，$?$ 对应该位 $\geq0$，$1$ 对应该位 $\geq1$，$0$ 无法很好解决，但是可以使用 $\geq0$ 的方案减去 $\geq1$ 的方案，枚举钦定每个 $0$ 变成 $\geq0$ 还是 $\geq1$，这样做是 $O(2^x)$。

钦定每个位置小于等于 $0$ 或 $1$，算出对应的和，使用高维前缀和可以做到 $O(L2^L)$。在此之后，$?$ 对应该位 $\leq1$，$0$ 对应该位 $\leq0$，$1$ 无法很好解决，但是可以使用 $\leq1$ 的方案减去 $\leq0$ 的方案，枚举钦定每个 $1$ 变成 $\leq1$ 还是 $\leq0$，这样做是 $O(2^y)$。

注意到 $\min(x,y,z)\leq\frac{L}{3}$，于是我们可以在 $O(L2^L)$ 时间预处理，$O(2^{\min(x,y,z)})$ 时间单次查询，总 $O(L2^L+2^{\frac{L}{3}})$ 时间内解决本题。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int f[1048576],g[1048576],h[1048576];
signed main(){
	int n,q; cin>>n>>q;
	for(int i=0;i<(1<<n);i++){
		char c; cin>>c;
		f[i]=g[i]=h[i]=c-'0';
	}
	for(int i=1;i<=n;i++) for(int j=0;j<(1<<n);j++) if((j>>(i-1))&1) g[j]+=g[j^(1<<(i-1))],h[j^(1<<(i-1))]+=h[j];
	while(q--){
		int a[n+1],cnt[3],pre=0,ans=0; cnt[0]=cnt[1]=cnt[2]=0;
		for(int i=1;i<=n;i++){
			char c; cin>>c;
			a[i]=((c=='?')?2:(c-'0'));
		}
		reverse(a+1,a+n+1);
		for(int i=1;i<=n;i++) cnt[a[i]]|=(1<<(i-1));
		if(__builtin_popcount(cnt[0])<=7){
			for(int i=1;i<=n;i++) if(a[i]==1) pre|=(1<<(i-1));
			for(int i=cnt[0];;i=(i-1)&cnt[0]){
				ans+=h[pre|i]*(-2*(__builtin_popcount(i)&1)+1);
				if(i==0) break;
			}
		}
		else if(__builtin_popcount(cnt[1])<=7){
			for(int i=1;i<=n;i++) if(a[i]==2) pre|=(1<<(i-1));
			for(int i=cnt[1];;i=(i-1)&cnt[1]){
				ans+=g[pre|i]*(-2*((__builtin_popcount(i)^__builtin_popcount(cnt[1]))&1)+1);
				if(i==0) break;
			}
		}
		else if(__builtin_popcount(cnt[2])<=7){
			for(int i=1;i<=n;i++) if(a[i]==1) pre|=(1<<(i-1));
			for(int i=cnt[2];;i=(i-1)&cnt[2]){
				ans+=f[pre|i];
				if(i==0) break;
			}
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```

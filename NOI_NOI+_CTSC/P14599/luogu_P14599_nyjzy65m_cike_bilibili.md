不会正着做怎么办？

容斥！

给一种十分复杂的容斥做法。

设 $f_i$ 表示前 $i$ 个位置的合法方案数，$g_i$ 表示 $[i-len+1,i]$ 为**第一个**出现的连续段的方案数。

处理好 $g_i$ 后，$f_i$ 是好求的，差不多是一个带权的前缀和形式，所以我们考虑 $g_i$ 的转移。

分讨一下：

+ 如果 $[i-len+1,i]$ 中的非 $-1$ 颜色数（后称颜色数）大于等于 $2$，则不可能相同，$g_i=0$。

+ 如果 $[i-len+1,i]$ 颜色数为 $0$，即全为 $-1$，则 $g_i = (k-1) f_{i-len}$，因为任意一种和上一个不一样的颜色都可以染。

+ 颜色数为 $1$，这个时候我们还要分讨 $a_{i-len}$ 的值。

  + $a_{i-len} \ne -1$，则如果其等于区间内的那个颜色，$g_i =0$，否则 $g_i =f_{i-len}$。
 
  + $a_{i-len} = -1$，这个时候我们不知道其是不是区间内的那个颜色，这会导致十分难处理。
 
这个时候出问题了，我们不知道 $a_{i-len}=-1$ 的时候怎么处理了，口胡一下发现这里的方案数是 $f_{i-len}$ 减去 $a_{i-len} = nxt_{i-len}$ 的合法方案数，这里的 $nxt_i$ 表示 $i$ 后第一个非 $-1$ 的值。

所以，我们再记一个 $f'_i$ 表示 $a_i =-1$，且**假设** $a_i = nxt_i$ 的方案数，类似的，记一个 $h_i$ 表示在这种假设下，$[i-len+1,i]$ 是第一个连续段的方案。

转移 $h_i,f'_i$ 可以类似分讨，发现只需要我们当前设的状态即可转移，于是转移四个 DP 数组即可。

事实上 $h_i$ 并不能算一个 DP，而可以看成一个分讨。

颜色数滑动窗口预处理一下即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define ui unsigned int
using namespace std;
namespace Yukina{
	inline int read(){
		int ans=0,w=1;
		char ch=getchar();
		while(ch<48||ch>57){
			if(ch=='-')w=-1;
			ch=getchar();
		}
		while(ch>=48&&ch<=57){
			ans=(ans<<1)+(ans<<3)+ch-48;
			ch=getchar();
		}
		return w*ans;
	}
	const int mod=1000000007;
	int n,k,lim; 
	int a[2000005];
	ll f[2000005],g[2000005],f1[2000005],h[2000005];
	int t[2000005],cnt[2000005],K[2000005],K1[2000005];
	int nxt[2000005];
	ll P[2000005];
	int main(){
		n=read(),k=read(),lim=read();
		P[0]=1;
		for(int i=1;i<=2000000;i++)P[i]=P[i-1]*k%mod;
		for(int i=1;i<=n;i++)a[i]=read();
		for(int i=n;i;i--){
			nxt[i]=nxt[i+1];
			if(a[i]!=-1)nxt[i]=a[i];
		}
		int col=0,c=0;
		for(int i=1;i<=lim;i++){
			if(a[i]!=-1){
				if(!t[a[i]])++col;
				t[a[i]]++;
			}else ++c;
		}
		for(int i=lim;i<=n;i++){
			K[i]=col,cnt[i]=c;
			if(a[i]==-1)K1[i]=col+(!t[nxt[i]]);//如果没有后面那个 
//			if(a[i]==-1)cerr<<i<<" "<<K[i]<<' '<<K1[i]<<'\n';
			if(a[i+1]!=-1){
				if(!t[a[i+1]])++col;
				t[a[i+1]]++;
			}else ++c;
			
			if(a[i-lim+1]!=-1){
				--t[a[i-lim+1]];
				if(!t[a[i-lim+1]])--col;
			}else --c;
		}
		f[0]=1;
		ll sumg=0,cnt1=0;
		for(int i=1;i<=n;i++){
			
			//g 第一次出现相同 
			if(i>=lim){
				if(K[i]>1)g[i]=0;
				else if(K[i]==0)g[i]=1ll*(k-(i>lim))*f[i-lim]%mod;
				else if(a[i-lim]==-1)g[i]=(f[i-lim]-f1[i-lim]+mod)%mod;
				else if(a[i-lim]!=nxt[i-lim+1])g[i]=f[i-lim];
			}
			//h 钦定当前和后面那个一样
			if(i>=lim){
				if(a[i]==-1){
					if(K1[i]>1)h[i]=0;
					else if(a[i-lim]==-1)h[i]=(f[i-lim]-f1[i-lim]+mod)%mod;
					else if(a[i-lim]!=nxt[i])h[i]=f[i-lim];
				} 
			}
			
			//f1 和后面一样的方案数
			if(a[i]==-1)f1[i]=(P[cnt1]-sumg-h[i]+mod+mod)%mod; 
			
			//f 前面都没有出现过
			if(a[i]==-1)++cnt1,sumg=sumg*k%mod;
			sumg=(sumg+g[i])%mod;
//			cerr<<cnt1<<' '<<sumg<<'\n';
			f[i]=(P[cnt1]-sumg+mod)%mod;
			
//			cerr<<i<<' '<<g[i]<<' '<<f[i]<<' '<<h[i]<<' '<<f1[i]<<' '<<nxt[i]<<'\n';
		}
		cout<<f[n]<<'\n';
		return 0;
	}
}
int main(){
	return Yukina::main();
}
```

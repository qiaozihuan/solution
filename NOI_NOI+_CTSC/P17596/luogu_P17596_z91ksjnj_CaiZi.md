比绝大多数双 $\log$ 好写的单 $\log$ 做法。

以下称题目中的 $k$ 为 $m$，记答案为 $s$。

考虑拆位，从高位到低位处理（最高位为第 $1$ 位），令 $v_k$ 表示第 $k$ 位代表的数值，令 $h_k(t)$ 表示 $t$ 从第 $k+1$ 位起至末尾的二进制串代表的数值。

假设我们枚举到第 $k$ 位，且求出了使得只考虑第 $1\sim k-1$ 位时合法时最小的 $t$，记作 $x$。我们尝试找到最小的 $t$ 使得考虑第 $1\sim k-1$ 位、并钦定第 $k$ 位为 $1$ 时合法，记作 $y$。分类讨论：
- 若 $\operatorname{OR}_{i=1}^n (a_i+x)$ 的第 $k$ 位为 $1$，那么 $y\gets x$。
- 否则，考虑枚举每个 $i$，求出将 $(a_i+x)$ 的第 $k$ 位变为 $1$ 至少要将其增加多少，所以 $y\gets x+\min\{v_k-h_k(a_i+x)\}$。因为此时所有 $(a_i+x)$ 的第 $k$ 位都为 $0$，所以肯定不会影响到第 $k-1$ 位。

接下来考虑求出来的 $y$ 怎么用。分类讨论：
- 若 $m$ 的第 $k$ 位为 $1$，如果你让 $\operatorname{OR}_{i=1}^n (a_i+x)$ 的第 $k$ 位为 $0$，那么更低位无论怎么做都是不合法的，所以我们只能让它的第 $k$ 位为 $1$，于是 $x\gets y$。
- 否则，因为 $\operatorname{OR}_{i=1}^n (a_i+x)$ 的前 $k-1$ 位与 $m$ 相等，你可以让它的第 $k$ 位为 $1$，这样它就比 $m$ 大了，于是 $s\gets\min\{s,y\}$。当然你也可以选择让它的第 $k$ 位保持不变，且不改变 $x$ 的值。

现在的复杂度是 $O(nq\log V)$，无法通过，考虑优化求 $y$ 的过程。

依旧假设枚举到第 $k$ 位，由上面的分析，我们不需要关心更高位，只要把 $\operatorname{OR}_{i=1}^n (a_i+x)$ 的第 $k$ 位变成 $1$ 且让 $y$ 最小就是对的。设 $x$ 的第 $k$ 位为 $u$，分类讨论：
- 若 $a_i$ 的第 $k$ 位为 $u$：那么此时相加后第 $k$ 位为 $h_k(a_i)+h_k(x)$ 的第 $k$ 位（接下来所有“它”指的都是 $h_k(a_i)+h_k(x)$）。考虑维护，显然无论如何，$h_k(a_i)+h_k(x)$ 的第 $k-1$ 位都为 $0$，因此维护出 $a_i$ 的第 $k$ 位为 $0/1$ 的 $h_k(a_i)$ 的最大值 $f_{k,0/1,1}$，然后判断。
- - 若 $f_{k,u,1}+h_k(x)<v_k$，那么显然此时所有此类 $a_i$ 都会使得它的第 $k$ 位为 $0$，所以令 $y\gets\min\{y,x+v_k-(f_{k,u,1}+h_k(x))\}$。
- - 否则，令 $y\gets\min\{y,x\}$。
- 若 $a_i$ 的第 $k$ 位为 $u\oplus1$：那么此时相加后第 $k$ 位为 $h_k(a_i)+h_k(x)+v_k$ 的第 $k$ 位（接下来所有“它”指的都是 $h_k(a_i)+h_k(x)+v_k$）。由于有加一个 $v_k$，$h_k(a_i)$ 如果过大有可能把它的第 $k-1$ 位变为 $1$，并把它的第 $k$ 位变为 $0$，这样就不合法了。不难发现它的第 $k-1$ 位和第 $k$ 位恰好有一位为 $1$，因此维护出 $a_i$ 的第 $k$ 位为 $0/1$ 的 $h_k(a_i)$ 的最小值 $f_{k,0/1,0}$，然后判断。
- - 若 $f_{k,u\oplus1,0}+h_k(x)+v_k\ge v_{k+1}$，那么显然此时所有此类 $a_i$ 都会使得它的第 $k$ 位为 $0$，并使得它的第 $k-1$ 位为 $1$，所以令 $y\gets\min\{y,x+v_k-(f_{k,u\oplus1,1}+h_k(x)+v_k-v_{k-1})\}$，减数越大越好所以我们会选择 $f_{k,u\oplus1,1}$ 而非 $f_{k,u\oplus1,0}$。
- - 否则，令 $y\gets\min\{y,x\}$。

预处理 $f$，时间复杂度 $O((n+q)\log V)$。

代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,o,n,q;
long long a[300001],m,s,x,y,z,f[60][2][2];
bool u;
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>t>>o;
	while(t--){
		cin>>n>>q;
		for(int i=1;i<=n;i++){
			cin>>a[i];
		}
		for(int k=0;k<=59;k++){
			f[k][0][0]=f[k][1][0]=LONG_LONG_MAX;
			f[k][0][1]=f[k][1][1]=LONG_LONG_MIN;
			for(int i=1;i<=n;i++){
				z=a[i]&((1ll<<k)-1);
				u=a[i]&(1ll<<k);
				f[k][u][0]=min(f[k][u][0],z);
				f[k][u][1]=max(f[k][u][1],z);
			}
		}
		s=0;
		while(q--){
			cin>>m;
			m^=o*s;
			s=LONG_LONG_MAX;
			x=0;
			for(int k=59;k>=0;k--){
				y=LONG_LONG_MAX;
				z=x&((1ll<<k)-1);
				u=x&(1ll<<k);
				if(f[k][u][1]!=LONG_LONG_MIN){
					if(f[k][u][1]+z>=(1ll<<k)){
						y=min(y,x);
					}
					else{
						y=min(y,x+(1ll<<k)-f[k][u][1]-z);
					}
				}
				if(f[k][u^1][1]!=LONG_LONG_MIN){
					if((f[k][u^1][0]+z+(1ll<<k))<=(1ll<<k+1)-1){
						y=min(y,x);
					}
					else{
						y=min(y,x+(1ll<<k+1)-f[k][u^1][1]-z);
					}
				}
				if(m&(1ll<<k)){
					x=y;
				}
				else{
					s=min(s,y);
				}
			}
			s=min(s,x);
			cout<<s<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```

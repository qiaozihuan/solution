做一次 KMP，设 $nxt_{i,j}$ 为当前匹配状态为 $i$ 时下一个填 $j$ 所转移到的位置。

显然有:$nxt_{i,j}=nxt_{next_i,j}$，若 $j=s_{i+1}$ 则 $nxt_{i,j}=i+1$。不存在的记作 $0$。

设 $f_{0,j}$ 为当前匹配状态为 $0$，末尾字符为 $j$ 时达到答案的期望步数，设 $f_i$ 为匹配状态为 $i$ 时达到答案的期望步数。

不妨假定 $f_{0,s_1}=f_1$。设 $w(i,j)$ 为字符 $i$ 下一个填 $j$ 的概率。

$$
f_{0,i}=1+\sum_{j} w(i,j)f_{0,j}
$$

$$
f_{i}=1+\sum w(i,j)f_{lst_{i,j}}
$$

其中若 $lst_{i,j}=0$ 就转移到 $f_{0,j}$。

考虑如何求解这个，显然不能暴力消元，考虑做一定量的 DP 简化状态数。

不妨将 $f_{0,j}$ 看作 $|V|$ 个未知数，我们通过 dp 求出 $f_{1}=g_0+\sum_{j}g_jf_{0,j}$ 的所有 $g$ 即可。也就是得到每个 $f$ 值被 $f_{0,j}$ 以及常数表达的多项式，显然每一项系数独立。不妨设对于 $f_i$ 而言这个多项式是 $(g_{i,0},g_{i,1}\dots )$

注意到一切的转移都是线性变换，且 $i$ 转移到的状态比 $i$ 大的有且只有 $i+1$。那么设 $g_{1,j}=1\times x+0$，放进转移，得到 $g_{n,j}$ 为一个 $kx+b$ 的形式，而 $g_{n,j}=0=kx+b$ 可以解出 $x$。

由此得到 $g_{1,j}$，暴力高斯消元即可。

设 $m$ 为字符集大小，复杂度为 $O(nm^2+m^3)$。

实现优秀可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 300500
const int p=998244353;
int id[128],dp[80],n,m,a[80][80],num,w[80][80],cnt[80];
int nxt[N],lst[N][80],f[N][80],g[N][80];
void ad(int &x,int y){
	x+=y;if(x>=p)x-=p;
}
void de(int &x,int y){
	x-=y;
	if(x<0)x+=p;
}
int power(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=1ll*ans*a%p;a=1ll*a*a%p;b>>=1;
	}
	return ans;
}
int s[N];
void Guass(){
	for(int i=1;i<=num;++i){
		int flg=0;
		for(int k=i;k<=num;++k)if(a[k][i]){
			for(int t=0;t<=num;++t)swap(a[i][t],a[k][t]);
			flg=1;
			break;
		}
		if(!flg)assert(0);
		for(int j=1;j<=num;++j)if(j!=i){
			int g=1ll*a[j][i]*power(a[i][i],p-2)%p;
			for(int k=0;k<=num;++k)de(a[j][k],1ll*a[i][k]*g%p);
		}
	}
}
void sol(){
	for(int i='a';i<='z';++i)id[i]=++num;
	for(int i='A';i<='Z';++i)id[i]=++num;
	for(int i='0';i<='9';++i)id[i]=++num;
	string in;cin>>in;n=in.size();
	for(int i=1;i<=n;++i){
		s[i]=id[in[i-1]];
		++cnt[s[i]];
		if(i<n)++w[id[in[i-1]]][id[in[i]]];
	}
	++w[id[in[n-1]]][id[in[0]]];
	for(int i=1;i<=num;++i)for(int j=1;j<=num;++j)w[i][j]=1ll*power(cnt[i],p-2)*w[i][j]%p;
	for(int i=2,j=0;i<=n;++i){
		while(j&&s[j+1]!=s[i])j=nxt[j];
		if(s[j+1]==s[i])++j;
		nxt[i]=j;
	}
	for(int i=0;i<n;++i){
		for(int j=0;j<=num;++j){
			if(j==s[i+1])lst[i][j]=i+1;
			else lst[i][j]=lst[nxt[i]][j];
		}
	}
	for(int k=0;k<=num;++k)f[1][k]=1;
	for(int i=1;i<n;++i){
		int iv=power(w[s[i]][s[i+1]],p-2);
		for(int k=0;k<=num;++k){
			f[i+1][k]=f[i][k];g[i+1][k]=g[i][k];
			de(g[i+1][k],(k==0)+(k&&lst[i][k]==0)*w[s[i]][k]);
		}
		for(int j=1;j<=num;++j){
			if(lst[i][j]!=i+1&&lst[i][j]){
				int x=w[s[i]][j];
				for(int k=0;k<=num;++k){
					de(f[i+1][k],1ll*f[lst[i][j]][k]*x%p);
					de(g[i+1][k],1ll*g[lst[i][j]][k]*x%p);
				}
			}
		}
		for(int k=0;k<=num;++k){
			f[i+1][k]=1ll*f[i+1][k]*iv%p;
			g[i+1][k]=1ll*g[i+1][k]*iv%p;
		}
	}
	for(int k=0;k<=num;++k)dp[k]=(-1ll*g[n][k]*power(f[n][k],p-2)%p+p)%p;
	for(int i=1;i<=num;++i){
		a[i][0]=1;a[i][i]=1;
		for(int j=1;j<=num;++j){
			if(j==s[1]){
				for(int k=1;k<=num;++k)de(a[i][k],1ll*dp[k]*w[i][j]%p);
				ad(a[i][0],1ll*dp[0]*w[i][j]%p);
			}
			else de(a[i][j],w[i][j]);
		}
	}
	Guass();
	int ans=dp[0];
	for(int i=1;i<=num;++i)ad(ans,1ll*a[i][0]*power(a[i][i],p-2)%p*dp[i]%p);
	ans=ans%p+p+1;ans%=p;
	cout<<ans<<"\n";
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	sol();
}
```

考虑优化，主要到我们记 $g$ 是一个很唐的事情，我们用 $g$ 组合出 $f_1$ 去解出 $f_{0,j}$，这导致了我们在预处理系数的时候多了 $m$ 倍的开销。

将其倒过来，先利用 $f_{0,j}$ 的转移式，将每个 $f_{0,j}$ 都表达为 $k_jf_1+b_j$，事实上 $k_j$ 只能是 $1$ 或者 $0$。这一步是 $O(m^3)$ 的。

然后直接将 $f_{1}$ 看作未知数，照搬 $g$ 的求法即可。

字符串匹配，考虑 kmp。

然后匹配，令 $f_{i,j}$ 表示前 $i$ 个字符拼接字符 $j$，显然有 $f_{i,j}\leftarrow i+1$ 或 $f_{fail_i,j}$。注意**必须递推**，暴力跳可以用类似 `aaaaaaaaaaaaab` 卡。

变成随机游走问题，套路高斯消元，$x_i$ 表示匹配 $i$ 位之后期望多少步到达 $n$，但时间炸了。

思考 kmp 特殊性质，发现向后只可能到 $x_{i+1}$。考虑移项，把 $x_{i+1}$ 移到一边，这样变成了 $x_i\rightarrow x_{i+1}$ 的递推。因为知道 $x_n$ 不知道 $x_1$，因此先令 $x_i=kx_1+b$，然后用 $x_n$ 解。

做完了？还没。$x_k$ 的转移一定从字符 $s_k$，故后继状态固定，但 $x_0$ 转移的字符未知，后继状态不固定。

因为 $x_0$ 与上次的字符有关，考虑 $y_j$ 表示因为字符 $j$ 导致匹配 $0$ 位的期望。因为递推依赖 $x_0$，且 $y$ 只和 $x_1$ 有关，同样表示为 $kx_1+b$ 直接高斯消元。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll K=130,N=3e5+K,P=998244353;
ll v[N],a[N],c[K][K],g[K][K];
ll f[N][K],k[N],b[N],n; char s[N];
void e(ll &x,ll y){x=(x+P+y%P)%P;}
ll iv(ll a){
	ll b=P-2,s=1;
	while(b){
		if(b&1) s=s*a%P;
		a=a*a%P,b>>=1;
	}
	return s;
}
int main(){
    scanf("%s",s+1),n=strlen(s+1);
	for(ll i=1;i<=n;i++) v[i]=s[i];
	sort(v+1,v+n+1);
	ll m=unique(v+1,v+n+1)-v-1;
	for(ll i=1;i<=n;i++)
	s[i]=lower_bound(v+1,v+m+1,s[i])-v;
	s[0]=s[n],v[1]=k[1]=1;
    for(ll i=0;i<n;i++) c[s[i]][s[i+1]]++;
    for(ll i=1;i<=m;i++){
    	for(ll j=1;j<=m;j++)
		e(g[i][i],c[i][j]); g[i][m+2]=g[i][i];
    	for(ll j=1;j<=m;j++)
    	if(j==s[1]) e(g[i][m+1],c[i][j]);
    	else e(g[i][j],-c[i][j]);
	}
	for(ll i=1;i<=m;i++){
		if(!g[i][i]){
			for(ll j=i+1;j<=m;j++)
			if(g[j][i]){
				for(ll k=1;k<m+3;k++)
				swap(g[i][k],g[j][k]);
				break;
			}
		}
		ll V=iv(g[i][i]);
		for(ll j=i+1;j<=m;j++){
			ll t=g[j][i]*V%P;
			for(ll k=1;k<m+3;k++)
			e(g[j][k],-t*g[i][k]);
		}
	}
	for(ll i=m;i;i--){
		ll I=i+n; k[I]=g[i][m+1];
		b[I]=g[i][m+2];
		for(ll j=i+1;j<=m;j++)
		e(k[I],-k[j+n]*g[i][j]),
		e(b[I],-b[j+n]*g[i][j]);
		ll t=iv(g[i][i]);
		k[I]=k[I]*t%P,b[I]=b[I]*t%P;
	}
	for(ll i=2;i<=n;i++){
		v[i]=P-P/i*v[P%i]%P,a[i]=a[i-1];
		while(a[i]&&s[a[i]+1]!=s[i])
		a[i]=a[a[i]];
		if(s[a[i]+1]==s[i]) a[i]++;
	}
	f[0][s[1]]=1;
    for(ll i=1;i<n;i++){
    	ll t=0,tv,I=i+1;
        for(ll j=1;j<=m;j++) t+=c[s[i]][j];
        e(k[I],t*k[i]),e(b[I],t*b[i]-t);
        for(ll j=1;j<=m;j++){
        	ll p=c[s[i]][j];
            if(j==s[I]) f[i][j]=I,tv=p;
			else{
				ll F=f[a[i]][j]; f[i][j]=F;
				if(!F) F=n+j;
				e(k[I],-p*k[F]),e(b[I],-p*b[F]);
			}
        }
    	tv=v[tv],k[I]=k[I]*tv%P,b[I]=b[I]*tv%P;
    }
	printf("%lld",((P-b[n])*iv(k[n])+1)%P);
    return 0;
}

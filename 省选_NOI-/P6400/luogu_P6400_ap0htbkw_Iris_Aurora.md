调了两天才过的的题，然后才发现有数组开小 + 数位 dp 记忆化的地方忘记判前导零。

首先发现位数积（记为 $S$）的大小一定小于这个数（记为  $T$），所以有 $S\le\sqrt{B}\le 10^9$。

发现数的大小不好枚举，考虑枚举 $S$ 的大小，因为 $1\le A\le B < 10^{18}$，所以 $T$ 中没有数字 $0$，$1$ 到 $9$ 的幂相乘可以被唯一表示为 $S=2^a3^b5^c7^d$。

我们枚举 $a,b,c,d$，并计算出 $T$ 的合法区间 $[\frac{L}{S},\frac{R}{S}]$，进行数位 dp 然后结果相减即可。

附上代码：


```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const ll MAXN = 1e6 + 10;
const ll MR = 30 + 5;
ll L,R,ans=0;
ll d2[10]={0,0,1,0,2,0,1,0,3,0};
ll d3[10]={0,0,0,1,0,0,1,0,0,2};
ll d5[10]={0,0,0,0,0,1,0,0,0,0};
ll d7[10]={0,0,0,0,0,0,0,1,0,0};
ll f[20][35][22][15][15];
ll pw2[MR],pw3[MR],pw5[MR],pw7[MR];
ll a[MR],cnt=0;
ll dfs(ll pos,ll c2,ll c3,ll c5,ll c7,bool lim,bool lead){
	if(!pos) return !c2&&!c3&&!c5&&!c7&&!lead;
	if(!lim&&!lead&&f[pos][c2][c3][c5][c7]!=-1) return f[pos][c2][c3][c5][c7];
	ll res=0,up=lim?a[pos]:9;
	FL(i,0,up){
		if(!i){
			if(lead) res+=dfs(pos-1,c2,c3,c5,c7,lim&&i==up,1);
			continue;
		}
		else if(c2-d2[i]>=0&&c3-d3[i]>=0&&c5-d5[i]>=0&&c7-d7[i]>=0)
			res+=dfs(pos-1,c2-d2[i],c3-d3[i],c5-d5[i],c7-d7[i],lim&&i==up,0);
	}
	if(!lim&&!lead) f[pos][c2][c3][c5][c7]=res;
	return res;
}
ll solve(ll x,ll c2,ll c3,ll c5,ll c7){
	cnt=0;
	while(x){
		a[++cnt]=x%10;
		x/=10;
	}
	return dfs(cnt,c2,c3,c5,c7,1,1);
}
void init(ll x){
	pw2[0]=pw3[0]=pw5[0]=pw7[0]=1;
	FL(i,1,MR-1){
		pw2[i]=pw2[i-1]*2;
		if(pw2[i]>x) break;
	}
	FL(i,1,MR-1){
		pw3[i]=pw3[i-1]*3;
		if(pw3[i]>x) break;
	}
	FL(i,1,MR-1){
		pw5[i]=pw5[i-1]*5;
		if(pw5[i]>x) break;
	}
	FL(i,1,MR-1){
		pw7[i]=pw7[i-1]*7;
		if(pw7[i]>x) break;
	}
	FL(i,0,MR-1){
		if(!pw2[i]||pw2[i]>x) continue;
		FL(j,0,MR-1){
			if(!pw3[j]||pw2[i]*pw3[j]>x) continue;
			FL(k,0,MR-1){
				if(!pw5[k]||pw2[i]*pw3[j]*pw5[k]>x) continue;
				FL(l,0,MR-1){
					if(!pw7[l]||pw2[i]*pw3[j]*pw5[k]*pw7[l]>x) continue;
					ll p=(pw2[i]*pw3[j]*pw5[k]*pw7[l]);
					ans+=solve(R/p,i,j,k,l)-solve((L-1)/p,i,j,k,l);
				}
			}
		}
	}
}
signed main(){
	memset(f,-1,sizeof(f));
	scanf("%lld%lld",&L,&R);
	init((ll)sqrt(R));
	printf("%lld\n",ans);
} 
```

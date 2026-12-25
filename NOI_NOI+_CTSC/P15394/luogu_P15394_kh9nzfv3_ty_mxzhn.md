来一种好写做法。

定义变进制数：第 $i$ 位上的数 $<i$，进位时 $i$ 个第 $i$ 位变成 $1$ 个第 $i+1$ 位。

1. 求 $p$ 的变进制数。
2. 计算 $\le p$ 答案。
3. 把变进制数 $+k$。不用特判因为可以直接自然溢出。
4. 计算 $\le p+k$ 答案。
5. 合并两个答案。

细节：可能会爆 long long，我们对 $10^{18}$ 取余数即可。
```cpp
#pragma GCC optimize("Ofast")
#include <bits/stdc++.h>
#define fi first
#define se second
#define mkp make_pair
#define psb push_back
#define pii pair<int,long long>
using namespace std;

typedef long long ll;
const ll inf=1e18+1;
const int N=2e5+7;
int x=0,id,n;
ll k,fc[N],fk[N];
void Mul(ll &a,ll b){
	if(b==0) a=0;
	else if(inf/b<=a) a=inf;
	else a*=b;
}
int tr[N];
ll su[N];
void upd(int p,int q){
	int x=p;
	for(;p<=n;p+=p&-p) tr[p]+=q,su[p]+=q*x;
}
int qry(int p){
	int r=0;
	for(;p>=1;p-=p&-p) r+=tr[p];
	return r;
}
pii cxl(int k){
	int s=0,p=0;
	ll r=0;
	for(int j=18;j>=0;j--){
		int q=p+(1<<j);
		if(q<=n&&s+tr[q]<k) r+=su[q],s+=tr[q],p=q;
	}
	return mkp(p+1,r);
}
long long rk[N],p[N];
void KT(){
	for(int i=1;i<=n;i++) su[i]=tr[i]=0;
	for(int i=n;i>=1;i--) rk[i]=qry(p[i]),upd(p[i],1);
}
void Shift(){
	for(int i=1;i<=n;i++) rk[i]+=k/fc[n-i],k%=fc[n-i];
	for(int i=n;i>=1;i--) rk[i-1]+=rk[i]/(n-i+1),rk[i]%=(n-i+1);
}
ll cw[N][2],pr[N],pl[N],a[N];
void Calc(int c){
	ll S=0;
	for(int i=1;i<=n;i++) su[i]=tr[i]=0;
	for(int i=1;i<=n;i++) upd(i,1),S+=i,pl[i]=pr[i]=a[i]=0;
	for(int i=1;i<=n;i++){
		pii w=cxl(rk[i]+1);
		a[i]=w.fi;
		if(i<n) pl[i+1]=(S*rk[i])%inf*(__int128)(fk[n-i-1])%inf,pl[i+1]=(pl[i+1]+(__int128)(inf-w.se)*fk[n-i-1]%inf)%inf;
		cw[i][c]=(__int128)(w.se)*fk[n-i]%inf,pr[i-1]=(__int128)(rk[i])*fk[n-i]%inf;
		upd(a[i],-1);
		S-=a[i];
	}
	for(int i=1;i<=n;i++) pl[i]=(pl[i-1]+pl[i])%inf,cw[i][c]=(cw[i][c]+pl[i])%inf;
	for(int i=n;i>=1;i--) pr[i]=(pr[i+1]+pr[i])%inf,cw[i][c]=(cw[i][c]+(__int128)(pr[i])*a[i]%inf)%inf;
	for(int i=1;i<=n;i++) cw[i][c]=(cw[i][c]+a[i])%inf;
}
signed main(){
	freopen("soperme.in" ,"r",stdin );
	freopen("soperme.out","w",stdout);
	scanf("%d%d%lld",&id,&n,&k);
	fc[0]=1;
	for(int i=1;i<=n;i++) fc[i]=fc[i-1],Mul(fc[i],i);
	fk[0]=1;
	for(int i=1;i<=n;i++) fk[i]=(__int128)(fk[i-1])*i%inf;
	for(int i=1;i<=n;i++) scanf("%d",&p[i]);
	KT(),Calc(0),Shift(),Calc(1);
	ll S=0;
	for(int i=1;i<=n;i++) S+=i;
	ll ans=(__int128)(rk[0])*S%inf*fk[n-1]%inf;
	for(int i=1;i<=n;i++) cw[i][1]=(cw[i][1]+ans)%inf;
	for(int i=1;i<=n;i++) cw[i][1]=(cw[i][1]-cw[i][0]+inf)%inf,printf("%lld\n",cw[i][1]);
	return 0;
}
```

喜提最劣解，比倒数第二慢 $0.4$ 秒。

对于一个子串，一个经典的转化是合并匹配的括号串，保留形如 `)))(((` 的串，`)))(((` 可以用二元组 $\{a,b\}$ 表示，答案即为 $a+b$。

先考虑 $k=1$，求所有子串的权值和，考虑序列分治，问题在于合并子串，$\{a,b\}$ 和 $\{c,d\}$ 合并后会变成 $\{a+\max(0,c-b),d+\max(0,b-c)\}$，只关心 $b,c$ 的大小关系，左侧贡献为 $a+b$ 或 $a-b$，右侧同理，答案即为贡献两两相加的和。由于 $b,c$ 的值不超过串长，使用桶排可以做到 $O(n\log n)$。

对于 $k>1$，一个子串 $[l,r]$ 的贡献是：

$$
\sum\limits_{1\leq l_{k-1}\leq l_k\leq \cdots\leq l_1\leq l\leq r\leq r_1\leq \cdots\leq r_{k-1}\leq n} ans(l,r)
\\
=ans(l,r)\binom{k+l-2}{l-1}\binom{n-r+k-1}{n-r}
$$

记 $f(l)=\binom{k+l-2}{l-1},g(r)=\binom{n-r+k-1}{n-r}$。

继续分治，本质上要求的是 $\sum\limits_{L\leq l\leq M<r\leq R} ans(l,r)f(l)g(r)$，分治时将贡献拆为两部分加和，设其为 $x,y$，即求 $\sum\limits_{L\leq l\leq M<r\leq R} (x+y)f(l)g(r)$，简单推导可得 $\sum (x+y)f(l)g(r)=(f(l)\sum yg(r))+(g(r)\sum xf(l))$，分治时维护 $\sum f(l),\sum xf(l),\sum g(r),\sum yg(r)$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=998244353;
int n,k;
string s;
ll fac[2000005],Ifac[2000005];
ll ksm(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b/=2;
	}
	return res;
}
ll C(int x,int y){
	if(x<y) return 0;
	return fac[x]*Ifac[y]%mod*Ifac[x-y]%mod;
}
ll f(int l){
	return C(k+l-2,l-1);
}
ll g(int r){
	return C(n-r+k-1,n-r);
}
void upd(ll &x,ll y){
	x+=y;
	if(x>=mod) x-=mod;
}
ll ans;
vector<pair<int,int>> L[1000005],R[1000005];
void solve(int l,int r){
	if(l==r){
		upd(ans,f(l)*g(r)%mod);
		return;
	}
	int mid=(l+r)/2;
	solve(l,mid);
	solve(mid+1,r);
	int A=0,B=0;
	for(int i=mid;i>=l;i--){
		if(s[i]=='('){
			if(!A) B++;
			else A--;
		}else{
			A++;
		}
		L[B].push_back({A,i});
	}
	int C=0,D=0;
	for(int i=mid+1;i<=r;i++){
		if(s[i]=='('){
			D++;
		}else{
			if(!D) C++;
			else D--;
		}
		R[C].push_back({D,i});
	}
	int lenl=mid-l+1,lenr=r-(mid+1)+1;
	ll Lsum1=0,Lsum2=0,Lcnt1=0,Lcnt2=0;
	for(int b=0;b<=lenl;b++){
		for(auto x:L[b]){
			int a=x.first,tl=x.second;
			upd(Lsum1,(a+b)*f(tl)%mod);
			upd(Lcnt1,f(tl));
		}
	}
	for(int c=0;c<=lenr;c++){
		ll Rsum1=0,Rsum2=0,Rcnt1=0,Rcnt2=0;
		for(auto x:R[c]){
			int d=x.first,tr=x.second;
			upd(Rsum1,(c+d)*g(tr)%mod);
			upd(Rcnt1,g(tr)%mod);
			upd(Rsum2,(d-c+mod)*g(tr)%mod);
			upd(Rcnt2,g(tr)%mod);
		}
		upd(ans,Rcnt1*Lsum2%mod);
		upd(ans,Rcnt2*Lsum1%mod);
		upd(ans,Lcnt1*Rsum2%mod);
		upd(ans,Lcnt2*Rsum1%mod);
		if(c<=lenl){
			for(auto x:L[c]){
				int a=x.first,tl=x.second;
				upd(Lsum2,(a-c+mod)*f(tl)%mod);
				upd(Lcnt2,f(tl)%mod);
				upd(Lsum1,mod-(a+c)*f(tl)%mod);
				upd(Lcnt1,mod-f(tl));
			}
		}
		
	}
	for(int i=0;i<=lenl;i++) L[i].clear();
	for(int i=0;i<=lenr;i++) R[i].clear();
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	cin>>s;s="#"+s;
	fac[0]=1;
	for(int i=1;i<=n+k;i++) fac[i]=fac[i-1]*i%mod;
	Ifac[n+k]=ksm(fac[n+k],mod-2);
	for(int i=n+k-1;i>=0;i--) Ifac[i]=Ifac[i+1]*(i+1)%mod;
	solve(1,n);
	cout<<ans<<"\n";
}
```

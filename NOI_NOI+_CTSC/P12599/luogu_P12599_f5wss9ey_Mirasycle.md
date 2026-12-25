NOI 2025 RP++

$\mu(ij)>0$ 的一个必要条件是 $\gcd(i,j)=1$，所以上述式子可以转化为

$$\sum\limits_{i=1}^n\sum\limits_{j=1}^n[\gcd(i,j)=1]ij\mu(ij)$$

互质情况下，$\mu(ij)=\mu(i)\mu(j)$。拆开即可。

令 $f(n)=n\mu(n)\sum\limits_{i=1}^n[\gcd(n,i)=1]i\mu(i)$，则上述式子为 $2\sum\limits_{i=1}^n f(i)-1$。

使用莫比乌斯反演处理后面这个式子，得到

$$\sum\limits_{i=1}^ni\mu(i)\sum\limits_{d\mid i,d\mid n}\mu(d)$$

枚举 $d$ 向上贡献即可。时间复杂度 $O(T+n\log n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int V=1e6;
const int maxn=1e6+10;
const int mod=998244353;
void add(int &x,int y){ x=x+y>=mod?x+y-mod:x+y; }
void sub(int &x,int y){ x=x<y?x-y+mod:x-y; }
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
int mu[maxn],p[maxn],vis[maxn],f[maxn],pre[maxn],m;
void init(){
	mu[1]=1;
	for(int i=2;i<=V;i++){
		if(!vis[i]){ p[++m]=i; mu[i]=-1; }
		for(int j=1;j<=m&&p[j]<=V/i;j++){
			vis[i*p[j]]=1;
			if(i%p[j]==0){ mu[i*p[j]]=0; break; }
			mu[i*p[j]]=-mu[i];
		}
	}
	for(int i=1;i<=V;i++) add(mu[i],mod);
	for(int d=1;d<=V;d++){
		int res=0; if(!mu[d]) continue; 
		for(int j=1;j*d<=V;j++){
			add(res,1ll*j*d%mod*mu[j*d]%mod);
			add(f[j*d],1ll*res*mu[d]%mod);
		}
	}
	for(int i=1;i<=V;i++) f[i]=1ll*i*mu[i]%mod*f[i]%mod;
	for(int i=1;i<=V;i++) pre[i]=pre[i-1],add(pre[i],f[i]);
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int T; cin>>T; init();
	while(T--){
		int n; cin>>n;
		cout<<(2ll*pre[n]+mod-1)%mod<<endl;
	}
	return 0;
}
```

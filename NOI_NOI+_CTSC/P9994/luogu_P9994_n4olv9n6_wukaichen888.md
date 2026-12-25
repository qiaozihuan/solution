首先注意到 12s 的时限，考虑根号做法。

将 $y_i$ 一样的点看成一类，大小为 $siz$。

- $siz\gt K$

	- 操作 $1$ 时对这类点暴力改，总复杂度 $O(n\times\frac{n}{K})$。
   
   - 操作 $2$ 时直接得到解。

- $siz\le K$

	- 操作 $1$ 时对 $X$ 打标记。
   
   - 操作 $2$ 时暴力求解，总复杂度 $O(nK\log10^9)$。

令 $K=\sqrt{\frac{N}{\log10^9}}$ 左右，比较卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+5,mod=1e9+7;
int n,m,K,a[N],b[N],cnt[N];
ll tag[N],sum[N],c[N];
vector<int>v1[N],v2[N];
ll power(ll x,ll y){
	if(!y) return 1ll;
	ll z=power(x,y>>1ll);
	z=(z*z)%mod;
	if(y&1) return (z*x)%mod;
	return z;
}
void add(ll &x,ll y){x+=y;(x>=mod)?x-=mod:1;}
char *p1,*p2,buf[10000005];
#define nc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,10000000,stdin),p1==p2)?EOF:*p1++)
int read(){
	int x=0,f=1;char ch=nc();
	while(ch<48||ch>57){if(ch=='-')f=-1;ch=nc();}
	while(ch>=48&&ch<=57){x=x*10+ch-48,ch=nc();}
	return x*f;
}
int main(){
	n=read(),m=read(),K=sqrt(max(1,n/25));
	for(int i=1;i<=n;i++)
		a[i]=read(),b[i]=read(),c[i]=read(),cnt[b[i]]++;
	for(int i=1;i<=n;i++) tag[i]=1;
	for(int i=1;i<=n;i++){
		if(cnt[b[i]]>=K){
			v1[a[i]].push_back(i);
			add(sum[b[i]],c[i]);
		}
		else v2[b[i]].push_back(i);
	}
	ll op,x,y;
	while(m--){
		op=read(),x=read();
		if(op==1){
			for(int i=0,p;i<v1[x].size();i++){
				p=v1[x][i];
				add(sum[b[p]],-c[p]);
				c[p]=c[p]*c[p]%mod;
				add(sum[b[p]],c[p]);
			}
			tag[x]=(tag[x]*2ll)%(mod-1ll);
		}
		else{
			y=sum[x];
			for(int i=0,p;i<v2[x].size();i++){
				p=v2[x][i];
				y+=power(c[p],tag[a[p]]);
			}
			printf("%lld\n",(y%mod+mod)%mod);
		}
	}
	return 0;
}
```

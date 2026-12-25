假设 $f_i$ 是斐波那契数列，即 $f_i=f_{i-1}+f_{i-2},f_0=f_1=1$。那么 $F_i=af_{i-2}+bf_{i-1}$。

想要 $m\mid af_{i-2}+bf_{i-1}$，让 $a\leftarrow m-a$，只要 $af_{i-2}\equiv bf_{i-1}\pmod m$。

我们假设 $g=\gcd(a,b,m)$，让 $a\leftarrow \dfrac ag,b\leftarrow \dfrac bg,m\leftarrow \dfrac mg$。

这时候，$\gcd(a,m),\gcd(b,m)$ 可能还不是 $1$，假设 $\gcd(a,m)=p,\gcd(b,m)=q$。可以知道 $\gcd(p,q)=1$。

等式两边同 $\bmod p$ 得到 $p\mid bf_{i-1}$，由于 $\gcd(b,p)=1$，得到 $p\mid f_{i-1}$。同理 $q\mid f_{i-2}$。

假设 $a=pA,b=qB,f_{i-2}=qC,f_{i-1}=pD$，那么 $AC\equiv BD\pmod \dfrac{m}{pq}$。也就是 $AB^{-1}\equiv C^{-1}D\pmod \dfrac{m}{pq}$。

注意到这样的 $\dfrac {m}{pq}$ 必然是原来 $m$ 的因数，这样的数不会超过 $128$ 个。我们可以用 `map` 存一个斐波那契对的 $p,q,C^{-1}D$ 即可。注意到 $\bmod m$ 意义下，斐波那契数列循环节长度是 $\mathcal O(m)$ 的。

复杂度：$\mathcal O(d(m)\times m\times \log m+n\log m)$。你可以用哈希去掉那个 $\log$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define MP make_pair
const int MAXN=1e5+5;
struct node{
	int x,y,z;
	node(int _x=0,int _y=0,int _z=0){x=_x,y=_y,z=_z;}
};
bool operator <(node x,node y){
	return (x.x!=y.x?x.x<y.x:(x.y!=y.y?x.y<y.y:x.z<y.z));
}
map<node,int> mp[MAXN];
int id[MAXN],tot,n,m,f[MAXN<<2];
inline int gcd(int x,int y){return y==0?x:gcd(y,x%y);}
void exgcd(int a,int b,int &x,int &y){
	if(b==0){x=1,y=0;return;}
	exgcd(b,a%b,y,x);
	y-=(a/b)*x;
}
int inv(int a,int m){
	int x,y;exgcd(a,m,x,y);
	return (x%m+m)%m;
}
int solve(){
	int a,b;cin>>a>>b;b=(m-b)%m;
	if(a==0) return 0;
	if(b==0) return 1;
	int g=gcd(m,gcd(a,b)),m0=m/g;
	a/=g,b/=g;
	int p=gcd(a,m0),q=gcd(b,m0),m1=m0/p/q,t=1ll*a/p*inv(b/q,m1)%m1;
	if(mp[m0].count(node(q,p,t))) return mp[m0][node(q,p,t)];
	else return -1;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	f[0]=0,f[1]=1;
	for(int i=2;i<=m;i++) if(m%i==0){
		int tot=1;
		while(tot==1||f[tot-1]!=0||f[tot]!=1) f[tot+1]=(f[tot]+f[tot-1])%i,++tot;
		for(int j=1;j<=tot;j++) if(f[j]&&f[j-1]) {
			int p=gcd(f[j-1],i),q=gcd(f[j],i),r=1ll*f[j]/q*inv(f[j-1]/p,i/p/q)%(i/p/q);
			if(!mp[i].count(node(p,q,r))) mp[i][node(p,q,r)]=j;
		}
	}
	while(n--) cout<<solve()<<'\n';
	return 0;
}
```

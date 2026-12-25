由于是模板，这里直接放算法流程。

首先你要弄一个函数，朴素 BSGS。

接着你要对 $1\le i\le \sqrt p+1$，每个 $i$ 计算 BSGS。

这时候复杂度高达 $O(p)$ 不可接受。

考虑优化，发现询问次数很多，可以降低每次询问的复杂度，提高预处理复杂度为代价。

具体的，你可以以 $\frac{p^{0.75}}{\log^{0.5} p}$ 为一块，预处理。

然后每次只需要 $p^{0.25}\times\log^{0.5} p$，可以线性筛优化，只计算质数的，其他数就是分解质因子后的和（因为 $\log ab=\log a+\log b$），这样总的就是 $\frac{p^{0.75}}{\log^{0.5} p}$。

询问部分，对于 $y<\sqrt p$，直接返回即可。

否则 $p=ky+b$。

$y$ 与 $\frac{-b}{k}$ 同余。

下来就是 $\log y$ 与 $\log{-b}-\log k$ 同余。

下来就是 $\log y$ 与 $\log {p-1}+\log{b}-\log k$ 同余。

其中只需要递归 $\log b$ 即可，剩下能直接得到答案。

或者 $p=(k+1)y+b-y$。

得到 $y$ 与 $\frac{y-b}{k+1}$ 同余。

最后变成 $\log{y-b}-\log{k+1}$，只需要递归 $\log{y-b}$ 即可，每次从两种找到递归更小的，一定减半，时间复杂度 $\log x$。

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
#define int long long
int b,p,n;
inline int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=p;
		}
		a*=a;
		a%=p;
		b>>=1;
	}
	return ans;
}
inline int phi(int x){
	int y;
	y=1;
	for(int i=2;i*i<=x;i++){
		if(x%i==0){
			int g;
			g=0;
			while(x%i==0){
				g++;
				x/=i;
			}
			y*=ksm(i,g-1);
			y*=i-1;
		}
	}
	if(x>1)
	y*=x-1;
	return y;
}
int ph;
int pdyg(int x){
	for(int i=1;i*i<=ph;i++){
		if(ph%i==0){
			if((i!=ph&&ksm(x,i)==1)||(ph/i!=ph&&ksm(x,ph/i)==1)){
				return 0;
			}
		}
	}
	return 1;
}
int fy(){
	ph=phi(p);
	int yg;
	for(int i=1;i<=p;i++){
		if(pdyg(i)){
			yg=i;
			break;	
		}
	}
	return yg;
}
gp_hash_table<signed, signed> zz;
int g;
int ks[1009];
inline int lg(int b){//log_a b,a^x=b
	int a=g;
	int B;
	B=sqrt(sqrt(p))*sqrt(__lg((int)sqrt(p)));
	int mi;
	mi=1e16;
	for(int i=0;i<B;i++){
		int g;
		g=b*ks[i]%p;
		if(zz[g]){
			mi=min(mi,zz[g]*B-B+i);
			return mi;
		} 
	}
	return (mi==1e16?-1:mi);
}
int bg[40009];
int ccc;
int hi;
inline int llg(int x){
	if(x<=sqrt(p+3)){
		return bg[x]%hi;
	}
	if(x==p-1){
		return ccc%hi;
	}
	int v,r;
	v=p/x;
	r=p%x;
	if(r<x-r)
	return (ccc%hi+llg(r)-bg[v]%hi+hi)%hi;
	else
	return (llg(x-r)-bg[v+1]%hi+hi)%hi;
}
bool vis[40009]; 
int qq[10009];
int inn;
signed main(){
	std::ios::sync_with_stdio(0);
	cin>>p>>g;
	hi=phi(p);
	int B;
	B=sqrt(sqrt(p))*sqrt(__lg((int)sqrt(p)));
	int cc;
	cc=ksm(g,B);int z;
	z=1;
	for(int i=0;i<=p/B;i++){
		zz[z]=i+1; 
		z*=cc;
		z%=p;
	}
	for(int i=0;i<B;i++){
		ks[i]=ksm(ksm(g,i),p-2)%p;
	}
	int jc;
	jc=min((int)sqrt(p)+3,(int)p-1);
	vis[1]=1;
	bg[1]=lg(1);
	int ygg;
	ygg=phi(p);
	for(int i=2;i<=jc;i++){
		if(!vis[i]){
			bg[i]=lg(i);
			qq[++inn]=i;
		}
		for(int j=1;j<=inn,qq[j]*i<=jc;j++){
			bg[qq[j]*i]=(bg[i]+bg[qq[j]])%ygg;
			vis[qq[j]*i]=1;
			if(i%qq[j]==0){
				break;
			}
		}
	}
	
	ccc=lg(p-1);
	int q;
	cin>>q;
	while(q--){
		int x;
		cin>>x;
		cout<<llg(x)<<"\n";
	}
	return 0;
}
```

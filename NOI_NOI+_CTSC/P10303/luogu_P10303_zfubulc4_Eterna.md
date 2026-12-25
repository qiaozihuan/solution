状压 dp，第一眼感觉记录可以得到的最小/最大的 $x$ 就可以，但是如果有 $f(x) = -|x|$ 这种就假了。

换成对 $x < 0$ 和 $x \ge 0$ 分别记录最小/最大的 $x$，发现会被 $c$ 影响正负性导致假掉。

因为只有 $|x| \le nV$ 会被 $c$ 影响正负性，直接对这个区域暴力记录即可。

时间复杂度 $\mathcal{O}\big(2^n n^2 V\big)$。

```cpp
#include<bits/stdc++.h>
#define int __int128
#define rd read()
#define gc getchar()
using namespace std;
inline int read(){
	register int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return ss*x;
}
inline void write(int x){
	if(x<0)return putchar('-'),write(-x);
	if(x>9)write(x/10);putchar(x%10+48);}
const int N=15,M=1<<N,V=225;
int n,s,a[N],b[N],c[N];
inline int _abs(int x){return x<0?-x:x;}
struct info{
	bool L,R;int A,B,C,D;bitset<V+V+3> T;
	inline void U(int x){
		if(_abs(x)<=V)T[x+V]=1;
		if(x<=0)!L?A=B=x,L=1:(A=min(A,x),B=max(B,x));
		if(x>=0)!R?C=D=x,R=1:(C=min(C,x),D=max(D,x));
	}
}f[M];
inline int F(int i,int x){return _abs(x)*a[i]+x*b[i]+c[i];}
signed main(){
	n=rd,s=rd;for(int i=0;i<n;++i)a[i]=rd,b[i]=rd,c[i]=rd;f[0].U(s);int S=(1<<n)-1;
	for(int i=0;i<=S;++i){
		for(int j=0;j<n;++j)if(~i>>j&1){
			int t=i|(1<<j);
			for(int x=-V;x<=V;++x)if(f[i].T[x+V])f[t].U(F(j,x));
			if(f[i].L)f[t].U(F(j,f[i].A)),f[t].U(F(j,f[i].B));
			if(f[i].R)f[t].U(F(j,f[i].C)),f[t].U(F(j,f[i].D));
		}
	}
	write(f[S].R?f[S].D:f[S].B);return 0;
}
```

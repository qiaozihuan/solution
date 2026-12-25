会了一种比较牛的做法，翻了一下题解区并未看见，记录一下。

首先这个实数 $x$ 没啥用，因为是除法下取整所以直接令 $x \gets \lfloor x \rfloor$ 即可。

推一波式子

$$
\begin{aligned}
ans &=\sum_{m=1}^M \sum_{n=1}^N\sum_{k=0}^{m-1} \lfloor {\frac{nk+x}{m}} \rfloor\\
  &=\sum_{m=1}^M \sum_{n=1}^N\sum_{k=0}^{m-1} {\frac{nk+x-(nk+x) \bmod m}{m}}  \\
  &= \sum_{m=1}^M \frac{1}{m}\sum_{n=1}^N (mx+ \frac{n*(m-1)*m}{2}-\sum_{k=0}^{m-1} { (nk+x)\bmod m }) \\
  &=NMx+\frac{NM(N+1)(M-1)}{8}- \sum_{m=1}^M \frac{1}{m}\sum_{n=1}^N \sum_{k=0}^{m-1} {(nk+x))\bmod m } \\

\end{aligned}
$$

接下来注意到 $k$ 取遍 $\bmod m$ 的完全剩余系，若设 $\gcd(n,m)=g,x'=x\bmod g$，则 $(nk+x)\bmod m = g\times(\frac{nk}{g} \bmod \frac{m}{g})+x'$，为形如 $x',g+x',2g+x',3g+x'......m-g+x'$ 的循环且每个数均取到 $g$ 次，所以

$$
\begin{aligned}

ans &=NMx+\frac{NM(N+1)(M-1)}{8}- \sum_{m=1}^M \frac{1}{m}\sum_{n=1}^N \sum_{k=0}^{m-1} {(nk+x))\bmod m } \\
  &=NMx+\frac{NM(N+1)(M-1)}{8}- \sum_{m=1}^M \frac{1}{m}\sum_{n=1}^N   g\frac{(m-g+x'+x')(\frac{m}{g})}{2} \\
  &=NMx+\frac{NM(N+1)(M-1)}{8}- \sum_{m=1}^M \sum_{n=1}^N (\frac{m-g}{2}+x') \\
  &=NMx+\frac{NM(N+1)(M-1)}{8}-\frac{NM(M+1)}{4}-\sum_{m=1}^M \sum_{n=1}^N (-\frac{g}{2}+x') \\
  &=NMx+\frac{NM(N+1)(M-1)}{8}-\frac{NM(M+1)}{4}+\frac{1}{2}\sum_{m=1}^M \sum_{n=1}^N \gcd(n,m)-\sum_{m=1}^M \sum_{n=1}^N (x \bmod gcd(n,m)) \\
\end{aligned}
$$

现在问题在于求后面那两个，第一个是经典问题，可以使用欧拉函数 + 杜教筛在 $O(n^{2/3})$ 的时间复杂度解决，考虑求第二个：

$$
\begin{aligned}

\sum_{m=1}^M \sum_{n=1}^N (x \bmod gcd(n,m)) 
&=\sum_{m=1}^M \sum_{n=1}^N (x - g\lfloor \frac{x}{g} \rfloor )\\
&=NMx-\sum_{m=1}^M \sum_{n=1}^N  g\lfloor \frac{x}{g} \rfloor \\
&=NMx-\sum_{g=1}^{\min(N,M)} g\lfloor\frac{x}{g}\rfloor \sum_{n=1}^{\lfloor\frac{N}{g}\rfloor}\sum_{m=1}^{\lfloor\frac{M}{g}\rfloor} [\gcd(n,m)=1]\\
&=NMx-\sum_{g=1}^{\min(N,M)} g\lfloor\frac{x}{g} \rfloor \sum_{d=1}^{\lfloor \frac{\min(N,M)}{g}\rfloor}
\mu(d) \lfloor \frac{N}{dg} \rfloor \lfloor\frac{M}{dg}\rfloor \\
&=NMx-\sum_{T=1}^{\min(N,M)} \lfloor \frac{N}{T} \rfloor \lfloor\frac{M}{T}\rfloor\sum_{g|T}g\lfloor\frac{x}{g} \rfloor \mu(\frac{T}{g})  \\
\end{aligned}
$$

到这里，直接求的话是 $n \log n$ 的，但我们可以使用杜教筛优化，设 $h(n)=\lfloor \frac{x}{g} \rfloor,H(T)=\sum_{g|T}g\lfloor\frac{x}{g} \rfloor \mu(\frac{T}{g})$，则 $H=(id \cdot h)\ast \mu$，所以 $H\ast1=(id\cdot h)\ast \mu \ast 1=(id\cdot h)\ast(\mu\ast 1)=id\cdot h$，而 $id \cdot h$ 的前缀和可以预处理后做到单次询问 $O(\log \sqrt n)$，非常快

最后总式子就是

$$
ans=\frac{NM(N+1)(M-1)}{8}-\frac{NM(M+1)}{4}+\sum_{T=1}^{\min(N,M)}\lfloor \frac{N}{T} \rfloor \lfloor\frac{M}{T}\rfloor (\frac{\phi(T)}{2}+H(T)) 
$$

使用杜教筛优化，时间复杂度约为 $O(B+TB\log B+TN^{2/3})$，$B$ 为预处理的阈值取 $n^{2/3}$，空间复杂度 $O(n)$

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define uint unsigned int
// #define int ll
const int N=1e3+10,MOD=998244353,M=1e6+10,PN=1e5,I2=499122177,I4=1ll*I2*I2%MOD,I8=1ll*I4*I2%MOD;
namespace fio{
	const int SZ=1<<20;
	const double eps=1e-10;
	char buf[SZ],*bgi=buf,*edn=buf,out[SZ],*ot=out;
	bool cz=1;
	int num[100],ln,pjz[15]={1,10,100,1000,10000,100000,1000000,10000000,100000000,1000000000};
	int gc(){return (bgi==edn&&buf==(edn=(bgi=buf)+fread(buf,1,SZ,stdin))?cz=0,EOF:*bgi++);}
	void flush(){fwrite(out,1,ot-out,stdout),ot=out;}
	void pc(char x){ot-out==SZ?flush():void(),*ot++=x;}
	struct A{
		A operator >> (int &x){
			x=0;char c=gc();int f=1;
			while(!isdigit(c)&&cz)c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=(x<<3)+(x<<1)+(c-'0'),c=gc();
			x*=f;
			return *this;
		}
		A operator >> (double &x){
			x=0;char c=gc();int f=1;double jz=0.1;
			while(!isdigit(c)&&cz)c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=x*10+(c-'0'),c=gc();
			if(c=='.'&&(c=gc()))
				while(isdigit(c))x+=jz*(c-'0'),c=gc(),jz*=0.1;
			x*=f;
			return *this;
		}
		A operator >> (char &x){
			x=gc();while(x==' '||x=='\n'||x=='\r')x=gc();
			return *this;
		}
		A operator >> (char *x){
			*x=gc();while(*x==' '||*x=='\n'||*x=='\r')*x=gc();
			while(!(*x==' '||*x=='\n'||*x=='\r'||*x==0)&&cz)*++x=gc();
			*x='\0';
			return *this;
		}
	}fin;
	struct B{
		~B(){flush();}
		B &operator << (long long x){
			if(x<0)pc('-'),x=-x;
			ln=0;
			if(!x)num[++ln]=0;
			while(x)num[++ln]=x%10,x/=10;
			while(ln)pc(num[ln]+'0'),ln--;
			return *this;
		}
		B &operator << (int x){
			if(x<0)pc('-'),x=-x;
			ln=0;
			if(!x)num[++ln]=0;
			while(x)num[++ln]=x%10,x/=10;
			while(ln)pc(num[ln]+'0'),ln--;
			return *this;
		}
		B &operator << (const char x){pc(x);return *this;}
		B &operator << (const char *x){while(*x!='\0')pc(*x++);return *this;}
		B &operator << (const string &x){for(char c:x)pc(c);return *this;}
	}fout;
	void double_wr(double x,int p){
		if(x<0)pc('-'),x=-x;
		long long y=(x*pjz[p]+0.5);
		long long z=y%pjz[p];y/=pjz[p];
		fout<<y;
		pc('.');
		for(int i=p;i>=1;i--)pc('0'+(z/pjz[i-1])%10);
	}
}
using fio::fin;
using fio::fout;
using fio::double_wr;
int mo[M],mos[M],phi[M],phis[M],pz[M],lp,h[M],hs[M];
bool us[M];
int n,m,x,ysc;
double ycl,wrk;
int pd[M],ld,pre_s[M];
int add(int x,const int y){
	x+=y;
	if(x>=MOD)x-=MOD;
	if(x<0)x+=MOD;
	return x;
}
struct HASH{
	int z[7535791],v[7535791],vis[7535791],now=1,MOD=7535791;
	int count(const int &x){
		int pos=x%MOD;
		while(vis[pos]==now&&v[pos]!=x){
			pos++;
			if(pos>=MOD)pos=0;
		}
		return vis[pos]==now&&v[pos]==x;
	}
	int &operator[](const int &x){
		int pos=x%MOD;
		while(vis[pos]==now&&v[pos]!=x){
			pos++;
			if(pos>=MOD)pos=0;
		}
		if(vis[pos]!=now||v[pos]!=x){
			z[pos]=0,v[pos]=x,vis[pos]=now;
		}
		return z[pos];
	}
	int find(const int &x){
		int pos=x%MOD;
		while(vis[pos]==now&&v[pos]!=x){
			pos++;
			if(pos>=MOD)pos=0;
		}
		return vis[pos]==now&&v[pos]==x?pos:MOD;
	}
	void clear(){now++;}
}sphi,sh;
int Sphi(int y){
	if(y<N)return phis[y];
	if(sphi.count(y))return sphi[y];
	int res=1ll*y*(y+1)/2%MOD;;
	for(int l=2,r;l<=y;l=r+1){
		r=y/(y/l);
		res=add(res,-1ll*(r-l+1)*Sphi(y/l)%MOD);
	}
	return sphi[y]=res;
}
int H(int y){
	if(y<N)return hs[y];
	if(sh.count(y))return sh[y];
	int res=0;
	if(x<y)res=pre_s[ld];
	else{
		int sy=upper_bound(pd+1,pd+1+ld,y)-pd-1;
		res=pre_s[sy];
		int l=pd[sy]+1,r=y;
		res=(1ll*res+1ll*(l+r)*(r-l+1)/2%MOD*(x/l))%MOD;
	}
	for(int l=2,r;l<=y;l=r+1){
		r=y/(y/l);
		res=add(res,-1ll*(r-l+1)*H(y/l)%MOD);
	}
	return sh[y]=res;
}
void solve(){
	double sx;
	fin>>n>>m>>sx;
	x=sx;
	ld=0;
	int res=0;
	for(int l=1,r;l<=x;l=r+1){
		r=x/(x/l);
		res=(1ll*res+1ll*(l+r)*(r-l+1)/2%MOD*(x/l))%MOD;
		pd[++ld]=r;
		pre_s[ld]=res;
	}
	sh.clear();
	for(int i=1;i<N;i++)h[i]=hs[i]=0;
	for(int i=1;i<N;i++){
		int pi=1ll*i*(x/i)%MOD;
		for(int j=i,sj=1;j<N;j+=i,sj++){
			h[j]=add(h[j],pi*mo[sj]);
		}
	}
	for(int i=1;i<N;i++)hs[i]=add(hs[i-1],h[i]);
	ysc=(1ll*n*m%MOD*(n+1)%MOD*(m-1)%MOD*I8%MOD-1ll*n*m%MOD*(m+1)%MOD*I4%MOD+1ll*MOD)%MOD;
	int mi=min(n,m);
	for(int l=1,r;l<=mi;l=r+1){
		r=min(n/(n/l),m/(m/l));
		ysc=(1ll*ysc+1ll*(1ll*(1ll*Sphi(r)-Sphi(l-1)+MOD)*I2%MOD+0ll+H(r)-H(l-1)+MOD)%MOD*(n/l)%MOD*(m/l))%MOD;
	}
	fout<<ysc<<'\n';
}
signed main(){
	mo[1]=phi[1]=1;
	for(int i=2;i<N;i++){
		if(!us[i]){
			mo[i]=-1;
			phi[i]=i-1;
			pz[++lp]=i;
		}
		for(int j=1,a;j<=lp&&(a=pz[j]*i)<N;j++){
			us[a]=1;
			if(i%pz[j]==0){
				mo[a]=0;
				phi[a]=phi[i]*pz[j];
				break;
			}
			mo[a]=-mo[i];
			phi[a]=phi[i]*phi[pz[j]];
		}
	}
	for(int i=1;i<N;i++)phis[i]=add(phis[i-1],phi[i]);
	solve();
	return 0;
}
/*
g++ -std=c++14 -Wall -O2 -o a a.cpp
time ./a < a.in > a.out
*/

```
::::

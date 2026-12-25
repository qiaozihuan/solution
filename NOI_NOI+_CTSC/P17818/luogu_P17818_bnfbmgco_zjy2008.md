显然原式有莫比乌斯反演：

$$
\sum_{i=l}^r \sum_{j=d}^u \gcd(i,j) = \sum_i \varphi(i) (\lfloor \dfrac{r}{i}\rfloor - \lfloor \dfrac{l-1}{i}\rfloor) (\lfloor \dfrac{u}{i}\rfloor - \lfloor \dfrac{d-1}{i}\rfloor)
$$

直接对这个式子做整除分块可以得到 $O(q(\sqrt r + \sqrt u))$，但是常数太大过不去。

考虑对 $i$ 根号分治：$i \le B$ 时直接计算，$i>B$ 时把除法下取整还原为：$\forall j,k$，在 $(ij,ik)$ 处增加 $\varphi(i)$，最终计算 $(l,d) \sim (r,u)$ 的矩形和。这里单点加次数为 $O(\dfrac{n^2}{B})$，查询次数 $O(q)$，可以用三层分块平衡二维数点复杂度。

最终得到 $O(n \sqrt q + qn^{\epsilon})$，GPT 写的代码：
```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
#ifndef SMALL_BLOCK
#define SMALL_BLOCK 32
#endif
#ifndef LARGE_BLOCK
#define LARGE_BLOCK 1024
#endif
const int N=300005,Mod=1000000007,S=SMALL_BLOCK,T=LARGE_BLOCK;
int n,q,B,phi[N],pr[N],cnt;
float inv[N];
struct IO{
	static const int Z=1<<20;
	char b[Z],out[Z];int p=0,len=0,t=0;
	inline char gc(){if(p==len)len=fread(b,1,Z,stdin),p=0;return p<len?b[p++]:0;}
	inline int read(){char c=gc();while(c<'0'||c>'9')c=gc();int x=0;do{x=x*10+c-'0';c=gc();}while(c>='0'&&c<='9');return x;}
	inline void write(int x){char s[15];int k=0;do{s[k++]=x%10+'0',x/=10;}while(x);if(t+k+1>=Z)flush();while(k)out[t++]=s[--k];out[t++]='\n';}
	void flush(){fwrite(out,1,t,stdout);t=0;}
}io;
struct query{int l,r,d,u;LL ans;};
struct event{int id,next;};
vector<query>Q;
vector<event>E;
int head[N],off[N],ptr[N];
// For S=32, divisor-count bounds guarantee that both arrays fit uint32_t.
uint32_t a[N],sum[N/S+2];
LL large[N/T+2];
inline void init(){
	phi[1]=1;
	for(int i=1;i<=B;++i)inv[i]=(1.0f+0x1p-20f)/i;
	for(int i=2;i<=n;++i){
		if(!phi[i])phi[i]=i-1,pr[++cnt]=i;
		for(int j=1;j<=cnt&&pr[j]<=n/i;++j){
			int p=pr[j];
			if(i%p==0){phi[i*p]=phi[i]*p;break;}
			phi[i*p]=phi[i]*(p-1);
		}
	}
}
inline void add(int x,int id){
	if(!x)return;
	E.push_back({id,head[x]});head[x]=(int)E.size()-1;
}
inline LL ask(int l,int r){
	LL ans=0;
	int x=l/S,y=r/S;
	if(x==y){for(int i=l;i<=r;++i)ans+=a[i];return ans;}
	for(int i=l;i<(x+1)*S;++i)ans+=a[i];
	int i=x+1;
	for(;i<y&&i%(T/S);++i)ans+=sum[i];
	for(;i+T/S<=y;i+=T/S)ans+=large[i/(T/S)];
	for(;i<y;++i)ans+=sum[i];
	for(int i=y*S;i<=r;++i)ans+=a[i];
	return ans;
}
int main(int argc,char**argv){
	n=io.read(),q=io.read();
	int target=max(1,(int)(sqrt((double)n*n/q)));
	B=1;while(B<=target/2)B*=2;
	if(argc>1)B=max(1,atoi(argv[1]));B=min(B,n);
	init();Q.resize(q);E.reserve(2*q+1);E.push_back({0,0});
	for(int i=0;i<q;++i){
		auto &z=Q[i];z.l=io.read()-1,z.r=io.read(),z.d=io.read()-1,z.u=io.read();
		for(int d=1;d<=B;++d){
			float v=inv[d];
			z.ans+=(LL)((int)(z.r*v)-(int)(z.l*v))*((int)(z.u*v)-(int)(z.d*v))*phi[d];
		}
		add(z.r,i+1);add(z.l,-i-1);
	}
	// CSR: the divisors d>B of each sweep coordinate x.
	for(int d=B+1;d<=n;++d)for(int x=d;x<=n;x+=d)++off[x+1];
	for(int x=1;x<=n+1;++x)off[x]+=off[x-1];
	vector<int>D(off[n+1]);copy(off,off+n+1,ptr);
	for(int d=B+1;d<=n;++d)for(int x=d;x<=n;x+=d)D[ptr[x]++]=d;
	for(int x=B+1;x<=n;++x){
		for(int j=off[x];j<off[x+1];++j){
			int d=D[j],w=phi[d];
			for(int y=d;y<=n;y+=d)a[y]+=w,sum[y/S]+=w,large[y/T]+=w;
		}
		for(int e=head[x];e;e=E[e].next){
			int id=E[e].id;
			if(id>0){auto &z=Q[id-1];z.ans+=ask(z.d+1,z.u);}
			else{auto &z=Q[-id-1];z.ans-=ask(z.d+1,z.u);}
		}
	}
	for(auto z:Q)io.write(z.ans%Mod);
	io.flush();return 0;
}
```

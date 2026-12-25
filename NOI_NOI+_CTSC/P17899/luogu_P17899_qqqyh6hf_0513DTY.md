首先，拆掉 $\varphi(i \times j)$ 为 $\frac {\varphi(i) \varphi(j) \gcd(i,j)}{\varphi (\gcd (i,j))}$

可以发现，$\frac {kg} {\varphi(kg)} \ge \frac {kg} {k\varphi(g)} = \frac {g} {\varphi(g)}$，因此，我们只需求 $\max_{l \le i < j \le r \land g \mid i \land g \mid j} \frac {\varphi(i) \varphi(j) g}{\varphi (g)}$。

再注意一下，$k \mid g$ 时，$\frac{gk}{\varphi(gk)}=\frac{g}{\varphi(g)}$，因此我们只考虑无平方因子的 $g$。（其实直接考虑 $g$ 也没问题，只是常数的差别，且不大）

发现一个数 $i$ 有用的 $g$ 个数不大，为 $D=2^ {\omega(i)}$ 级别，$n \le 5\times 10^5$ 时 $\sum D = 4383072$。考虑对右端点扫描线，对每个 $g$ 维护一个单调栈，按 $\varphi$ 值降序，加点 $j$ 时弹掉前面比它小的并算贡献，遇到第一个比它大的也算贡献，贡献记在 $i$ 处，树状数组单点加后缀 max 即可。（赛时不知道谁提了一嘴莫队，这题还 5.5s，我以为正解真是莫队，爆了，赛后仔细一想发现自己是沙子）

时间复杂度 $O(D n \log n)$，空间复杂度 $O(Dn)$，常数较小，$D$ 均摊下来约为 $8$。

::::success[code]

```cpp
#include<bits/stdc++.h>
#include<cassert>
using namespace std;
#define ll long long
// #define int ll
namespace fio{
	const int SZ=1<<20;
	const double eps=1e-10;
	char buf[SZ],*bgi=buf,*edn=buf,out[SZ],*ot=out;
	int num[100],ln,pjz[15]={1,10,100,1000,10000,100000,1000000,10000000,100000000,1000000000};
	#define gc() (bgi==edn&&buf==(edn=(bgi=buf)+fread(buf,1,SZ,stdin))?EOF:*bgi++)
	#define flush() (fwrite(out,1,ot-out,stdout),ot=out)
	#define pc(C) (ot==out+SZ&&flush(),*ot++=C)
	struct A{
		template<typename T>
		A &operator >> (T &x){
			x=0;char c=gc();int f=1;
			while(!isdigit(c))c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=(x<<3)+(x<<1)+(c-'0'),c=gc();
			x*=f;
			return *this;
		}
		A &operator >> (double &x){
			x=0;char c=gc();int f=1;double jz=0.1;
			while(!isdigit(c))c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=x*10+(c-'0'),c=gc();
			if(c=='.'&&(c=gc()))
				while(isdigit(c))x+=jz*(c-'0'),c=gc(),jz*=0.1;
			x*=f;
			return *this;
		}
		A &operator >> (char &x){
			x=gc();while((x==' '||x=='\n'||x=='\r')&&x!=EOF)x=gc();
			return *this;
		}
		A &operator >> (char *x){
			*x=gc();while(*x==' '||*x=='\n'||*x=='\r')*x=gc();
			while(!(*x==' '||*x=='\n'||*x=='\r'||*x==EOF))*++x=gc();
			*x='\0';
			return *this;
		}
	}fin;
	struct B{
		~B(){flush();}
		template<typename T>
		B &operator << (T x){
			ln=0;
			if(!x)num[++ln]=0;
			if(x<0){pc('-'),num[++ln]=-(x%10),x=-(x/10);}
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
const int N=5e5+100;
int n,m;
int a[N],phi[N];
int p[N],lp;
int us[N],fus[N];
int st[N],ed[N];
int ps[N*20];
struct inm{
	int l,r,id;
}q[N];
ll ysc[N];
ll s[N];
#define lowbit(X) (X&-X)
void add(int x,ll y){while(x<=n)s[x]=max(s[x],y),x+=lowbit(x);}
ll query(int x){
	ll res=0;
	while(x)res=max(res,s[x]),x-=lowbit(x);
	return res;
}
void radd(int x,ll y){add(n-x+1,y);}
ll rquery(int x){return query(n-x+1);}
vector<int>stk[N];
void add(int id){
	for(int i=st[a[id]];i<=ed[a[id]];i++){
		int p=ps[i];
		while(!stk[p].empty()&&phi[a[stk[p].back()]]<=phi[a[id]]){
			radd(stk[p].back(),1ll*phi[a[stk[p].back()]]*phi[a[id]]*p/phi[p]);
			stk[p].pop_back();
		}
		if(!stk[p].empty())
			radd(stk[p].back(),1ll*phi[a[stk[p].back()]]*phi[a[id]]*p/phi[p]);
		stk[p].push_back(id);
	}
}
signed main(){
	fin>>n;
	for(int i=1;i<=n;i++)fin>>a[i];
	phi[1]=1;
	for(int j=1;j<N;j++)ed[j]=1;
	for(int i=2;i<N;i++){
		if(!us[i]){
			p[++lp]=i;
			phi[i]=i-1;
			for(int j=min(1ll*i*i,N+1ll);j<N;j+=i*i){
				fus[j]=1;
			}
		}
		for(int j=1;1ll*i*p[j]<N&&j<=lp;j++){
			us[i*p[j]]=1;
			if(i%p[j]==0){
				phi[i*p[j]]=phi[i]*p[j];
				break;
			}
			phi[i*p[j]]=phi[i]*phi[p[j]];
		}
		if(!fus[i])
			for(int j=i;j<N;j+=i)ed[j]++;
	}
	for(int i=1;i<N;i++)st[i]=st[i-1]+ed[i-1];
	for(int i=1;i<N;i++)ed[i]=st[i]-1;
	for(int i=1;i<N;i++)
		if(!fus[i])
			for(int j=i;j<N;j+=i)ps[++ed[j]]=i;
	// cout<<ed[N-1];
	fin>>m;
	for(int j=1;j<=m;j++){
		int l,r;
		fin>>l>>r;
		q[j]=(inm){l,r,j};
	}
	sort(q+1,q+1+m,[](inm i,inm j){return i.r<j.r;});
	int j=0;
	for(int i=1;i<=m;i++){
		while(j<q[i].r)add(++j);
		ysc[q[i].id]=rquery(q[i].l);
	}
	for(int i=1;i<=m;i++){
		fout<<ysc[i]<<"\n";
	}
	return 0;
}
/*
g++ -O2 -std=c++14 -Wall -o a a.cpp
./a < a.in > a.out
*/
```
::::

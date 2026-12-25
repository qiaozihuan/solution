# sol
做这个题的时候输在完全没想过容斥/ll。

一个感觉比较直观的想法是设状态 $f_{T,i,S}$ 表示在 $T$ 时刻走到点 $i$ 且四种物品的获得情况为 $S$ 的方案数。然后发现 $f_{T,i,S}$ 只会从 $f_{T-1,x_1,y_1}$ 和 $f_{T-2,x_2,y_2}$ 转移过来，而 $T$ 又很大，可以考虑用矩阵来优化，式子不难就不列了。还有一个问题是要计算的是在 $T$ 秒内的方案数，而我们只能算出恰好为 $T$ 的方案数。可以考虑对图改造一下：新加一个虚拟点 $n+1$，从 1 指向这个点，这个点再指向自己，权值都设置为 16，时间要多给 1 秒。

当然这个东西是过不了的，主要问题在于矩阵大小太大了，于是我们考虑通过容斥将第三维状态省去。我们枚举一个集合 $T$ ，表示只能选择 $T$ 内的数的方案数，可得答案为 $\sum\limits_{T}calc_T\times{-1}^{4-\left|T\right|}$。再套用刚刚分析的做法就可以得到正解了。时间复杂度为 $O(Mn^3\log T)$，但是要带八倍常数。

# 代码
```
#include<bits/stdc++.h>
using namespace std;

#define LL long long
#define LD long double
#define fi first
#define se second
#define pb push_back
#define pii pair<LL,LL>
#define mem(a,x) memset((a),(x),sizeof(a))

//#define long long int
#define LLL __int128

template<typename type>
inline void read(type &x)
{
	x=0;bool flag(0);char ch=getchar();
	while(!isdigit(ch)) flag=ch=='-',ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	flag?x=-x:0;
}

template<typename type>
inline void write(type x,bool mode=1)//0为空格，1为换行
{
	x<0?x=-x,putchar('-'):0;static short Stack[50],top(0);
	do Stack[++top]=x%10,x/=10; while(x);
	while(top) putchar(Stack[top--]|48);
	mode?putchar('\n'):putchar(' ');
}

LL qsm(LL a,LL b,LL mod){
	LL ans=1,sum=a;
	while(b){
		if(b&1) ans=ans*sum%mod;
		sum=sum*sum%mod;
		b>>=1;
	}
	return ans;
}

const LL N=60,M=16,mod=5557;

struct Matrix{
	LL n,m;
	LL a[N][N];
	friend Matrix operator *(const Matrix x,const Matrix y){
		Matrix nw;
		nw.n=x.n,nw.m=y.m;
		for(LL i=0;i<nw.n;i++){
			for(LL j=0;j<nw.m;j++){
				nw.a[i][j]=0;
				for(LL k=0;k<x.m;k++){
					nw.a[i][j]=(nw.a[i][j]+x.a[i][k]*y.a[k][j])%mod;
				}
			}
		}
		return nw;
	}
}init,step;

LL n,m,ti;

vector<pair<LL,LL> > g[N],g2[N];

char s[N];

map<char,LL> mp;

Matrix initx(){
	Matrix x;
	x.n=x.m=2*n;
	for(LL i=0;i<x.n;i++) for(LL j=0;j<x.m;j++) x.a[i][j]=(i==j);
	return x;
}

Matrix qsm(Matrix a,LL b){
	Matrix ans=initx();
	while(b){
		if(b&1) ans=ans*a;
		a=a*a;
		b>>=1;
	}
	return ans;
}

void solve(){
	read(n),read(m);
	for(LL i=1;i<=m;i++){
		LL u,v;
		read(u),read(v);
		scanf("%s",s+1);
		LL len=strlen(s+1);
		LL cnt=0;
		for(LL j=1;j<=len;j++) cnt+=(1<<mp[s[j]]);
		g[u].push_back({v,cnt});
		g2[v].push_back({u,cnt});
	}
	n++;
	g[1].push_back({n,M});
	g2[n].push_back({1,M});
	g[n].push_back({n,M});
	g2[n].push_back({n,M});
	read(ti);
	LL ans=0;
	for(LL S=0;S<M;S++){
		LL cnt=0;
		for(LL j=0;j<4;j++) cnt+=((S>>j)&1);
		init.n=1,init.m=2*n;
		for(LL j=0;j<2*n;j++) init.a[0][j]=0;
		init.a[0][0]=1;
		for(auto [v,w]:g[1]){
			init.a[0][v+n-1]++;
		}
		step.n=step.m=2*n;
		for(LL i=0;i<n;i++){
			for(LL j=0;j<2*n;j++) step.a[j][i]=(j==i+n);
		}
		for(LL i=n;i<2*n;i++){
			for(LL j=0;j<2*n;j++) step.a[j][i]=0;
			for(auto [v,w]:g2[i-n+1]){
				step.a[v+n-1][i]++;
				if((w&S)==w) step.a[v-1][i]++;
			}
		}
//		step.a[n][n]++;
		init=init*qsm(step,ti+1);
		ans=(ans+init.a[0][n-1]*(cnt&1?mod-1:1))%mod;
//		write(init.a[0][n-1]);
	}
	write(ans);
}

int main(){
//	freopen("cyb.in","r",stdin);
//	freopen("cyb.out","w",stdout);
	mp['B']=0;
	mp['J']=1;
	mp['M']=2;
	mp['P']=3;
	LL T=1;
//	read(T);
	while(T--){
		solve();
	}
}
```cpp

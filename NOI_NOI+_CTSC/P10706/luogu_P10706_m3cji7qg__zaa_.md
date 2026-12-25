## 分析
不难想到对于每个质因子分别进行计算，但是我们发现可能会重，所以需要考虑容斥。

我们发现由于 $a_i\le5\times 10^5$，所以最多有 $6$ 个不同的质因子，于是我们可以 $2^6$ 枚举这些质因子组成的不同的数，然后容斥系数就是 $(-1)^p$，$p$ 代表不同质因子个数。

然后考虑树上怎么做这些，由于我们总的新组成数的个数是 $2\times 10^5 \times 64$ 的，所以我们可以思考在每个节点上直接记录儿子有哪些数，但是直接记会超时。

所以考虑 dsu on tree，这样子我们能直接保存重儿子记录的东西，然后加入的结点个数就只有 $n\log n$ 了。

## Code
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops,fast-math")
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast,unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4.1,sse4.2,avx,avx2,popcnt,tune=native")
//#include <immintrin.h>
//#include <emmintrin.h>
#define ll long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define pii pair<int,int>
#define fi first
#define se second
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
mt19937_64 rnd(time(0));
#define rand() abs((int)rnd())
const int N=5e5+5,base=999983,Mod=998244353;
char buf[(1<<21)+5],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
//int _base=1;
//inline int mol(const int x){return x-Mod*((__int128)_base*x>>64);}
//inline void Add(int &x,const int y){x=mol(x+y);}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,a[N];
vector<int>q[N];
int d[N][64],O[N];
int prime[N],tot;bool isp[N];
int lst[N];
int cnt[N],son[N],bg[N],ed[N],idx,id[N];
int sum[N],siz[N];
void dfs1(int x,int faz){
	siz[x]=1;bg[x]=++idx;id[idx]=x;
	for(auto y:q[x]){
		if(y==faz)continue;
		dfs1(y,x);siz[x]+=siz[y];
		if(siz[y]>siz[son[x]])son[x]=y;
	}ed[x]=idx;
}
int answer[N];
void dfs2(int x,int faz){
	for(auto y:q[x]){
		if(son[x]!=y&&y!=faz){
			dfs2(y,x);
			For(i,bg[y],ed[y]){
				int u=id[i];
				For(ss,0,O[u]-1){
					int v=d[u][ss];
					sum[v]+=Mod-a[u];
					(sum[v]>=Mod?sum[v]-=Mod:1);
				}
			}
		}
	}if(son[x]) dfs2(son[x],x);
	ll res=0;
	for(auto y:q[x]){
		if(son[x]!=y&&y!=faz){
			For(i,bg[y],ed[y]){
				int u=id[i];
				For(ss,0,O[u]-1){
					int v=d[u][ss];
					if(cnt[v]&1) (res+=1ll*sum[v]*a[u])%=Mod;
					else (res+=1ll*(Mod-sum[v])*a[u])%=Mod;
				}
			}For(i,bg[y],ed[y]){
				int u=id[i];
				For(ss,0,O[u]-1){
					int v=d[u][ss];
					sum[v]+=a[u];
					(sum[v]>=Mod?sum[v]-=Mod:1);
				}
			}
		}
	}For(ss,0,O[x]-1){
		int v=d[x][ss];
		if(cnt[v]&1) (res+=1ll*sum[v]*a[x])%=Mod;
		else (res+=1ll*(Mod-sum[v])*a[x])%=Mod;
	}For(ss,0,O[x]-1){
		int v=d[x][ss];
		sum[v]+=a[x];
		(sum[v]>=Mod?sum[v]-=Mod:1);
	}
	answer[x]=res;
}int zhi[N];
signed main(){
//	_base=((__int128)_base<<64)/Mod;
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read();
	For(i,1,n) a[i]=read();
	isp[0]=isp[1]=1;
	For(i,2,N-5){
		if(!isp[i]) prime[++tot]=i;
		For(j,1,tot){
			if(i*prime[j]>N-5) break;
			isp[i*prime[j]]=1;
			if(i%prime[j]==0)break;
		}
	}For(i,1,tot)For(j,1,(N-5)/prime[i])lst[j*prime[i]]=prime[i],cnt[j*prime[i]]++;
	For(i,1,n){
		int last=-1,x=a[i];int tot=0;
		while(x!=1){
			if(last!=lst[x]) zhi[++tot]=lst[x];
			last=lst[x];
			x/=lst[x];
		}For(j,1,(1<<tot)-1){
			int p=1;
			For(t,1,tot) if(j&(1<<(t-1))) p=p*zhi[t];
			d[i][O[i]++]=p;
		}
	}For(i,2,n){
		int u=read(),v=read();
		q[u].push_back(v);
		q[v].push_back(u);
	} dfs1(1,0);dfs2(1,0);
	For(i,1,n) printf("%d\n",answer[i]);
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```

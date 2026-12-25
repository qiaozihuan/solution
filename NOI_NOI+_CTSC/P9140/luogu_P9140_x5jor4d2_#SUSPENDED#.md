### Solution：

考虑 $\lfloor c_{p} / v_{p} \rfloor$ 最大的 $item(v_{p}, c_{p})$，最后的答案一定是尽量多取。

当 $i$ 足够大时，$f_{i+v_{p}} = f_{i} + c_{p}$。

由于本题为完全背包，而 $V$ 远大于 $v_{i}$，故考虑**同余最短路**，模 $v_{p}$。

发现无法定义图中边的边权，最后会陷入无限负环，无法最短路。

令 $f_{i} = g_{i} \bmod m + \lfloor \frac{i}{v_{p}} \rfloor \times c_{p}$。

对于 $g_{i}$ 求最短路，对于 $f_{i}$ 取物品 $(v_{x}, c_{x})$ 并转移到 $f_{j}$。

等价于 

$$f_{i+c_{x}} = g_{i} \bmod m + \lfloor \frac{i}{v_{p}} \rfloor \times c_{p} + c_{x} = g_{i} \bmod m + c_{x} + (\lfloor \frac{i}{v_{p}} \rfloor - \lfloor \frac{i+v_{x}}{v_{p}} \rfloor) \times c_{p} + \lfloor \frac{i+v_{x}}{v_{p}} \rfloor \times c_{p}$$

转换到

$$g_{j} \bmod m + \lfloor \frac{j}{v_{p}} \rfloor \times c_{p}$$

### 参考代码

code:
```cpp
#include<bits/stdc++.h> 
using namespace std;
#define For(i,n) for(int i=1;i<=n;i++)
#define Fork(i,k,n) for(int i=k;i<=n;i++)
#define ForkD(i,k,n) for(int i=n;i>=k;i--)
#define Rep(i,n) for(int i=0;i<n;i++)
#define ForD(i,n) for(int i=n;i;i--)
#define RepD(i,n) for(int i=n;i>=0;i--)
#define Forp(x) for(int p=pre[x];p;p=next[p])
#define Forpiter(x) for(int &p=iter[x];p;p=next[p])  
#define Lson (o<<1)
#define Rson ((o<<1)+1)
#define MEM(a) memset(a,0,sizeof(a));
#define MEMI(a) memset(a,0x3f,sizeof(a));
#define MEMi(a) memset(a,128,sizeof(a));
#define MEMx(a,b) memset(a,b,sizeof(a));
#define INF (0x3f3f3f3f)
#define F (1000000007)
#define pb push_back
#define mp make_pair
#define fi first
#define se second
#define vi vector<int> 
#define pi pair<int,int>
#define SI(a) ((a).size())
#define Pr(kcase,ans) printf("Case #%d: %lld\n",kcase,ans);
#define PRi(a,n) For(i,n-1) cout<<a[i]<<' '; cout<<a[n]<<endl;
#define PRi2D(a,n,m) For(i,n) { \
						For(j,m-1) cout<<a[i][j]<<' ';\
						cout<<a[i][m]<<endl; \
						} 
#pragma comment(linker, "/STACK:102400000,102400000")
#define ALL(x) (x).begin(),(x).end()
#define gmax(a,b) a=max(a,b);
#define gmin(a,b) a=min(a,b);
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
ll mul(ll a,ll b){return (a*b)%F;}
ll add(ll a,ll b){return (a+b)%F;}
ll sub(ll a,ll b){return ((a-b)%F+F)%F;}
void upd(ll &a,ll b){a=(a%F+b%F)%F;}
inline int read()
{
	int x=0,f=1; char ch=getchar();
	while(!isdigit(ch)) {if (ch=='-') f=-1; ch=getchar();}
	while(isdigit(ch)) { x=x*10+ch-'0'; ch=getchar();}
	return x*f;
} 
#define MAXN (60+10)
ll v[MAXN],c[MAXN];
ll f[500000+10];
int main()
{
//	freopen("D.in","r",stdin);
//	freopen(".out","w",stdout);
	int n=read(),q=read(),p=1;
	For(i,n) {
		cin>>v[i]>>c[i];
		if(v[i]*c[p]<v[p]*c[i]) {
				p=i;
		}
	}
	const ll M=v[p],w=c[p];
	Rep(i,M) f[i]=-1e18;f[0]=0;
	For(i,n) {
		int ma=__gcd(v[i],M);
		Rep(j,ma) {
			for(int t=j,_=0;_<2;_+=t==j){
				int q=(t+v[i])%M;
				if(f[t]!=-1e18)
					gmax(f[q],f[t]+c[i]-(t+v[i])/M *w)
				t=q;
			}
		}
	}
	For(i,q) {
		ll qv;
		cin>>qv; ll p=qv%M;
		if(f[p]==-1e18)puts("-1");
		else {
			cout<<f[p]+qv/M*w<<endl;
		}
	}
	return 0;
}


```

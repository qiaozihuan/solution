## 分析
考虑如何暴力，显然的，我们可以进行 DP，记录 $dp_{i,a,b}$ 表示已经分完前 $i$ 个数字，目前 $q$ 子序列中的最大值，$r$ 子序列中的最小值，然后能得都一个 $O(n^3)$ 的暴力。

然后你发现如果 $a>b$，那么后面的数只能对 $a,b$ 中一个造成影响，所以我们后面的分别取大于 $a$ 的最长上升子序列，小于 $b$ 的最长下降子序列一定是最优的，如果对于一个大于 $a$ 的数，
如果其不在最长上升子序列中，将它放入 $r$ 中即可，其余的同理，总能构造出取到最长上升子序列和最长下降子序列。

那么我们现在只需要讨论 $a<b$ 的时候该如何做了。注意到，我们可以将 $a,b$ 合并成一个东西表示，因为 $[a+1,b-1]$ 肯定前面没有出现。

然后你可以记录 $f_i$ 表示前面 $i$ 个数字，大于 $p_i$ 的被分到了 $r$ 内，小于 $p_i$ 的被分到了 $q$ 内，$i$ 随便分哪个的答案贡献，由于这样子分 $p_i$ 一定有贡献，所以 $f_i$ 可以直接通过 $\max(f_{L}+1,f_{R}+1)$ 进行转移（$L$ 表示小于 $p_i$ 的最大值的位置，$R$ 表示大于 $p_i$ 的最小值）。

然后我们枚举 $i$，假设 $i+1$ 过后 $a>b$ 了，那我们此时的 $a,b$ 一定有一个是 $p_i$，因为如果 $p_i$ 没有贡献的话，那么我们在前面 $a,b$ 中位置最大的进行计算，一定能更优，然后后面的上升子序列或下降子序列可以不取 $[a,b]$ 中的数，因为后面会计算 $[a,b]$ 中的数为结尾的，取了反倒不好进行计算。最后从后往前做扫描线，枚举 $p_i$ 是 $a,b$ 中的哪一个。

## 代码
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops,fast-math")
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast,unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4.1,sse4.2,avx,avx2,popcnt,tune=native")
//#include <immintrin.h>
//#include <emmintrin.h>
#define int long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define fi first
#define se second
#define pii pair<int,int>
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,base=999983,Mod=998244353;
const int base2=1000033,Mod2=1e9+7;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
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
int f[N],val[N],id[N];
int pre[N],suf[N];
inline int lowbit(int x){return x&(-x);}
struct BIT1{
	int tr[N];
	inline void build(){For(i,0,n+1)tr[i]=0;}
	inline void add(int x,int k){
		x=max(x,1ll);
		while(x<=n){
			tr[x]=max(tr[x],k);
			x+=lowbit(x);
		}
	}inline int qry(int x){
		int res=0;x=min(x,n);
		while(x){
			res=max(res,tr[x]);
			x-=lowbit(x);
		}return res;
	}
}T1;
struct BIT2{
	int tr[N];
	inline void build(){For(i,0,n+1)tr[i]=0;}
	inline void add(int x,int k){
		x=min(x,n);
		while(x){
			tr[x]=max(tr[x],k);
			x-=lowbit(x);
		}
	}inline int qry(int x){
		int res=0;
		x=max(x,1ll);
		while(x<=n){
			res=max(res,tr[x]);
			x+=lowbit(x);
		}return res;
	}
	
}T2;
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	int T=read();
	while(T--){
		T1.build(),T2.build();
		n=read();
		id[0]=0;id[n+1]=0;
		For(i,1,n)a[i]=read(),id[a[i]]=i;
		set<int>S;
		S.insert(0);S.insert(n+1);
		For(i,0,n+1) f[i]=0;
		For(i,1,n){
			int L=(*prev(S.lower_bound(a[i])));
			int R=(*S.lower_bound(a[i]));
			f[i]=max(f[id[L]]+1,f[id[R]]+1);
			pre[i]=L;suf[i]=R;
			S.insert(a[i]);
		}int ans=0;
		Rof(i,n,1){
			ans=max(ans,f[i]+T1.qry(pre[i])+T2.qry(pre[i]));
			ans=max(ans,f[i]+T1.qry(suf[i])+T2.qry(suf[i]));
			T2.add(a[i],T2.qry(a[i])+1);
			T1.add(a[i],T1.qry(a[i])+1);
		}printf("%lld\n",ans);
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```

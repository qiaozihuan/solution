挺简单一道题，怎么没人写题解。

考虑最近错位排列有什么特征，注意到如果 $n$ 为偶数那么由于差值至少大于等于一，所以我们将 $1,2$ 交换，$3,4$ 交换，$5,6$ 交换……$n-1,n$ 交换，只有这种情况满足条件。

考虑奇数，这时候我们无法构造出最小值等于 $n$ 的，于是考虑能不能构造出 $n+1$，你发现我们选择三个连续位置的 $x,x+1,x+2$，他们之间交换是可以得到最小值为 $4$ 的（$x+2,x,x+1$ 或者 $x+1,x+2,x$），剩下的按照偶数情况处理就行了，这样子就要求 $x$ 一定是个奇数，然后考虑对所有可能的情况进行排序，考虑如何快速判断两种情况哪个字典序更小，考虑这两种情况开头分别为 $x,y$，假设 $x<y$，那么我们知道 $x,y$ 都是奇数，且他们只可能在 $[x,y+2]$ 中不同，考虑 $[x,y+2]$ 中位置更靠前的在 $[x+3,y-1]$ 之间的数只是交换奇偶两个，而两种情况交换的位置明显不同（$x$ 是交换偶奇，而 $y$ 是交换奇偶），那么就可以判断，如果在 $[x,x+2]$ 或者 $[y,y+2]$ 中，手模一下可以发现这两个区间最多有两个位置上的值相同，于是你找 $[x,y+2]$ 中位置最靠前的三个就可以判断了（可以用 ST 表维护）。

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
int n,k;
int a[N],p[N];
pii gg[N];
int tot=0;
int st[N][21],lg[N];
inline int qry(int l,int r){
	if(l>r) return 1e16;
	int k=lg[r-l+1];
	return min(st[l][k],st[r-(1<<k)+1][k]);
}inline int calc(pii x,int k){
	if(a[k]>x.fi+2){
		return ((a[k])^1);
	}
	if(a[k]<x.fi){
		return ((a[k]-1)^1)+1;
	}
	if(a[k]==x.fi){
		if(x.se==0) return x.fi+2;
		else return x.fi+1; 
	}
	if(a[k]==x.fi+1){
		if(x.se==0) return x.fi;
		else return x.fi+2; 
	}
	if(a[k]==x.fi+2){
		if(x.se==0) return x.fi+1;
		else return x.fi; 
	}
}
int z[N],cnt;
inline bool cmp(pii x,pii y){
	int L,R;
	if(x.fi>y.fi)L=y.fi,R=x.fi+2;
	else L=x.fi,R=y.fi+2;
	cnt=0;z[++cnt]=L-1,z[++cnt]=R+1;
//	cout<<x.fi<<" "<<x.se<<" "<<y.fi<<" "<<y.se<<" "<<L<<" "<<R<<endl;
//	For(i,1,n) cout<<calc(x,i)<<" ";puts("");
//	For(i,1,n) cout<<calc(y,i)<<" ";puts("");
	For(T,1,3){
		int mn=1e16;
		For(i,1,cnt-1){
			mn=min(mn,qry(z[i]+1,z[i+1]-1));
		}
		if(mn==1e16)return 0;
		if(calc(x,mn)<calc(y,mn)) return 1;
		if(calc(x,mn)>calc(y,mn)) return 0;
		For(i,1,cnt){
			if(z[i]>a[mn]){
				Rof(j,cnt,i) z[j+1]=z[j];
				z[i]=a[mn];cnt++;
				break;
			}
			if(i==n){
				z[++cnt]=a[mn];
			}
		}
	}return 0;
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	lg[0]=-1;
	For(i,1,N-5) lg[i]=lg[i/2]+1;
	int T=read();
	while(T--){
		n=read();k=read();
		For(i,1,n) a[i]=read(),p[a[i]]=i;
		if(n%2==0){
			if(k>1){
				puts("-1");
				continue;
			}
			For(i,1,n) printf("%lld ",((a[i]-1)^1)+1);
			puts("");
			continue;
		}
		if(k>=n){
			puts("-1");
			continue;
		}p[0]=1e16,p[n+1]=1e16;
		For(i,0,n+1) st[i][0]=p[i];
		For(j,1,20)For(i,1,n-(1<<j)+1){
			st[i][j]=min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
		}tot=0;
		For(i,1,n/2){
			gg[++tot]={i*2-1,0};//3 1 2
			gg[++tot]={i*2-1,1};//2 3 1
		}sort(gg+1,gg+tot+1,cmp);
		For(i,1,n){
			printf("%lld ",calc(gg[k],i));
		}puts("");
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}/*
1
5 4
2 4 1 5 3

*/

```

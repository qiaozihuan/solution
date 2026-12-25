首先我们发现关于挨着一个位置的回文串，回文自动机是非常好用的，于是我们可以思考如何使用回文自动机解决这道题目。

首先先将回文自动机建出来，正着建回文自动机是右端点是挨着的，然后倒着建就是左端点挨着的，然后我们得到一些回文串的最长回文前缀，然后倍增跳知道跳到要到达的长度。

至于怎么知道每个回文串出现的最前面的位置 $bg$，就是每次将遍历到的位置的 $bg$ 修改一下，但是所有能被它跳 fail 跳到的位置都需要更改，然后最后将 fail 树的图建出来，然后将它的 $bg$ 更改为子树最小值。

然后询问由于是随机的，我们直接枚举所有长度为 $i$ 的回文串也不会超时。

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
#define pii pair<int,int>
#define fi first
#define se second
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
int n,Q;
char s[N];
struct P_AM{
	int ch[N][27],f[N][21],len[N],fail[N],num[N],bg[N];
	int tot=1;
    int getfail(int x,int i){
        while(i+len[x]+1>=n||s[i+len[x]+1]!=s[i]) x=fail[x];
        return x;
    }vector<int>q[N],e[N];
    void dfs(int x,int faz){
    	f[x][0]=faz;
    	For(i,1,19) f[x][i]=f[f[x][i-1]][i-1];
    	for(auto y:q[x])dfs(y,x),bg[x]=min(bg[x],bg[y]);
	}
	void build(){
		int x=0;
        len[1]=-1;
        fail[0]=1;
		Rof(i,n-1,0){
			int c=s[i]-'a';
			int now=getfail(x,i);
			if(!ch[now][c]){
				fail[++tot]=ch[getfail(fail[now],i)][c];
				ch[now][c]=tot;
				len[tot]=len[now]+2;
				num[tot]=num[fail[tot]]+1;
				e[len[tot]].push_back(tot);
			}
			x=ch[now][c];
			bg[x]=i;
		}
		For(i,0,tot){
			if(i==1) continue;
			q[fail[i]].push_back(i);
		}
		dfs(1,1);
	}inline int qry(int x,int y){
		int ans=n+1;
		for(auto i:e[y]){
			int p=i;
//			cout<<p<<endl;
			Rof(j,19,0){
				if(len[f[p][j]]>=x) p=f[p][j];
			}
			if(len[p]==x) ans=min(ans,bg[i]+1);
		}return (ans==n+1?-1:ans);
	}
}PAM;

signed main(){
//	_base=((__int128)_base<<64)/Mod;
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read(),Q=read();
	scanf("%s",s);
	PAM.build();
	while(Q--){
		int x=read(),y=read();
		printf("%lld\n",PAM.qry(x,y));
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```

时间复杂度：$O(n\log n)$。

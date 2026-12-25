## 思路

由于我们要求上下对称，左右对称，并且 $l_i$ 正好为偶数，所以我们可以将它看作四个一模一样的部分，然后每个部分要求是一个阶梯状的图形，然后将 $n$ 除以 $4$，$l_i$ 除以 $2$。然后我们需要要求每一层都是阶梯状的，并且从下到上每一层都包含上一层。

发现现在的 $l_i$ 是 $\le 10$ 的，所以满足条件阶梯状的一层是不超过 $66198$，于是可以状态压缩，然后进行 DP，转移需要一个高维后缀和，比较复杂的一点在于对于相邻两层不同的 $l_i$，我们无法对他进行后缀和，对于 $l_i$ 转移到 $l_i+1$，对于一个状态 $s$ 我们可以找到一个最大的 $t$ 使得它被 $s$ 包含，然后将 $s$ 转移到 $t$ 即可。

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
#define ll long long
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
const int N=1e5+5,base=999983,Mod=147744151;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){((x+=y)>=Mod)&&(x-=Mod);}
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
int n,h;
int a[N];
unordered_map<ll,int>id;
int cnt=0;
vector<int>q[N];
int gg[N],use[N];
vector<int>mp[11];

void dfs(int x,int k){
	if(x==k+1){
		cnt++;use[cnt]=0;
		ll v=0;
		For(i,1,k) q[cnt].push_back(gg[i]),v=v*10ll+gg[i],use[cnt]+=gg[i];
		id[v]=cnt;
		mp[k].push_back(cnt);
		return;
	}
	if(x==1){
		gg[x]=k;
		dfs(x+1,k);
	}else{
		For(i,1,gg[x-1]){
			gg[x]=i;
			dfs(x+1,k);
		}
	}
}
int dp[2][255][67005];
signed main(){
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read(),h=read();
	if(n%4!=0){
		puts("0");
		return 0;
	}
	n/=4;
	For(i,1,h) a[i]=read()/2;
	dfs(1,0);
	For(i,1,a[1]) dfs(1,i);
	vector<int>ss,e;
	ll v=0;
	For(i,1,a[1]){
		v=v*10ll+a[1];
	}
	 dp[0][0][id[v]]=1;
	 For(i,1,a[1]) reverse(mp[i].begin(),mp[i].end());
	 a[0]=a[1];
	For(i,1,h){
		memset(dp[i&1],0,sizeof(dp[i&1]));
		if(a[i]!=a[i-1]){
			for(auto j:mp[a[i-1]])For(s,0,n)if(dp[(i-1)&1][s][j]){
				ll v=0;
				For(t,0,a[i]-1) v=v*10ll+min(q[j][t],a[i]);
				Add(dp[(i-1)&1][s][id[v]],dp[(i-1)&1][s][j]);
			}
		}
		Rof(j,a[i],2)for(auto t:mp[a[i]])if(q[t][j-1]!=q[t][j]){
			e=q[t];
			e[j-1]--;
			ll v=0;
			For(o,0,e.size()-1)v=v*10+e[o]; 
			if(id.count(v)){
				int p=id[v];
				For(s,0,n)if(dp[(i-1)&1][s][t]){
					Add(dp[(i-1)&1][s][p],dp[(i-1)&1][s][t]);
				}
			}
		}
		for(auto t:mp[a[i]])For(j,0,n){
			if(dp[(i-1)&1][j][t]){
				if(j+use[t]<=n)Add(dp[i&1][j+use[t]][t],dp[(i-1)&1][j][t]); 
			}
		}
	}
	int ans=0;For(t,1,cnt)(ans+=dp[h&1][n][t])%=Mod;
	printf("%lld\n",ans);
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```

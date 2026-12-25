## 解题思路

首先按关键点建出一棵虚树，设虚树的节点树为 $k$，则剩余 $n-k$ 个点可以分为插在边上或者挂在边下（在边上或者是边上的点的儿子）。

先考虑插边上的情况。

我们假设有 $i$ 个点插边上，则可以转化为一个分组的组合问题（按边分组）。

我们有 $k-1$ 条边和 $n-k$ 个点，则一开始有 $k-1$ 条边，第一个点可以选 $k-1$ 条边，然后被插入的这条边就会被这个点分成两条，以此类推，最后会被方案数为 $(k-1)k(k+1) \dots (k+i-2)$，然后还要乘上选点的方案 $C_{n-k}^i$。

然后用 Purfer 序列 $2$ 性质，将剩余 $n-k-i$ 个点与当前 $k+i$ 个节点的树合并为一个新连通块即可。方案数为：$n^{(n-k-i+1)-2}(k+i)\prod 1$。

然后特判下插入的点为新的根节点的情况即可。

## Code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
namespace FastIO{
	const int Size=1<<21;
	char ibuf[Size],obuf[Size],*p1=ibuf,*p2=ibuf,*p3=obuf;
	#define getchar() (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,Size,stdin),p1==p2)?EOF:*p1++)
	#define putchar(x) (p3-obuf<Size?(*p3++=(x)):(fwrite(obuf,1,p3-obuf,stdout),p3=obuf,*p3++=(x)))
	inline void flush(){if(p3>obuf) fwrite(obuf,1,p3-obuf,stdout),p3=obuf;}
	template<class T>
	T read(T&x){
		x=0;bool f=false;char ch=getchar();
		while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
		while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch&0xF),ch=getchar();
		x=(f?-x:x);return x;
	}template<class T>
	int reads(T*s){
		char ch=getchar();int len=0;
		while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
		while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
		s[len]='\0';return len;
	}template<class T>
	T readd(T&x){
		x=0;bool f=false;char ch=getchar();
		while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
		while(isdigit(ch)) x=x*10+(ch&0xF),ch=getchar();
		if(ch=='.'){ch=getchar();T d=1;while(isdigit(ch)) d*=0.1,x+=d*(ch&0xF),ch=getchar();}
		x=(f?-x:x);return x;
	}template<class T>
	void write(T x,char ch=' '){
		if(x<0) putchar('-'),x=-x;
		char tmp[41];int cnt=0;
		while(x>9) tmp[cnt++]=x%10+'0',x/=10;tmp[cnt++]=x+'0';
		while(cnt) putchar(tmp[--cnt]);putchar(ch);
	}template<class T>
	void writes(T x,int l=0,int r=-1){
		if(~r){for(int i=l;i<=r;i++) putchar(x[i]);}
		else{for(int i=l;x[i];i++) putchar(x[i]);}
	}template<class T>
	void writed(T x,int p=6,char ch=' '){
		if(x<0) putchar('-'),x=-x;
		T d=0.5;for(int i=0;i<p;i++) d*=0.1;x+=d;
		ll g=(ll)(x);p?write(g,'.'):write(g,ch);
		if(p){T f=x-g;for(int i=0,d;i<p;i++) f*=10,d=(int)(f),putchar(d+'0'),f-=d;putchar(ch);}
	}
}
using namespace FastIO;
const int N=1e6+10,MOD=998244353;
struct chain_forward_star{int nxt,to;}edge[N<<1];
int head[N],dfn[N],siz[N],son[N],top[N],fa[N],dep[N],p[N],fac[N],infac[N],pw[N],n,m,ecnt,dcnt,ans,cnt;
bool vis[N],mark[N];
int qpow(int a,int b){int res=1;while(b){if(b&1) res=1ll*res*a%MOD;a=1ll*a*a%MOD,b>>=1;}return res;}
inline int C(int n,int m){if(n<m) return 0;return 1ll*fac[n]*infac[n-m]%MOD*infac[m]%MOD;}
inline void add(int u,int v){edge[++ecnt]={head[u],v},head[u]=ecnt;}
void dfs(int u){
	vis[u]=mark[u];
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		dfs(v),vis[u]|=vis[v];
	}
	if(!mark[u]){
		int son=0;
		for(int i=head[u];i;i=edge[i].nxt){
			if(vis[edge[i].to]) son++;
		}
		if(son>=2){
			mark[u]=true;
			cnt++;
		}
	}
}
int solve(int n,int cnt){
	int res=0;
	for(int i=0;i<=n-cnt;i++){
		int tmp=1ll*C(n-cnt,i)*fac[cnt+i-2]%MOD*infac[cnt-2]%MOD;
		if(i<n-cnt) tmp=1ll*tmp*(cnt+i)%MOD*pw[n-cnt-i-1]%MOD;
		res=(res+tmp)%MOD;
	}
	return res;
}
int main(){
	fac[0]=pw[0]=1;
	for(int i=1;i<=N-10;i++) fac[i]=1ll*fac[i-1]*i%MOD;
	infac[N-10]=qpow(fac[N-10],MOD-2);
	for(int i=N-11;~i;i--) infac[i]=1ll*infac[i+1]*(i+1)%MOD;
	read(n),read(m);
	for(int i=1;i<=N-10;i++) pw[i]=1ll*pw[i-1]*n%MOD;
	for(int i=2,x;i<=n;i++) read(x),add(x,i);
	for(int i=1;i<=m;i++) read(p[i]),vis[p[i]]=mark[p[i]]=true;
	cnt=m,dfs(1);
//	write(cnt,'\n');
	ans=(ans+solve(n,cnt))%MOD;
//	write(ans,'\n');
	if(cnt<n) ans=(ans+1ll*(n-cnt)*solve(n,cnt+1)%MOD)%MOD;
//	write(cnt,'\n');
	write(ans,'\n');
	flush();
	return 0;
}
```

## 题意

有一个边权为大小关系的树，求多少个排列满足条件。

## 切入

比较显然的树形 DP。

设 $dp_{u,i}$ 表示在 $u$ 这棵子树中排列合法且 $u$ 在子树中的排名为 $i$ 的方案数。然后就是比较经典的序列合并。

这里排名大小关系是数越小就排名越大。

## 设状态

设 $u$ 当前处理的儿子节点为 $v$，排名为 $j$，假设 $v$ 要小于 $u$，则 $u$ 更新后的排名应为 $i+j$ 到 $i+siz_v$（$siz_v$ 为子树大小），因为 $u$ 原本**恰好**有 $i-1$ 个节点比他小，且子树 $v$ 内**至少**有 $j$ 个节点（算上了 $v$）比他小，**至多**有 $siz_v$ 个比他大，所以确定新排名的上下界。

然后我们可以枚举新的排名 $k$，先给出柿子：

$ dp_{u,k}=\sum C_{k-1}^{i−1}×C_{siz[u]+siz[v]−k}^{siz[u]−i}×dp_{u,i}×dp_{v,j} $

可以这么想，一共有 $siz_u+siz_v$ 个数，现在固定了 $u$ 为 $k$，我们要在 $u$ 子树中那 $i-1$ 个比 $u$ 大的添入小于 $k$ 的数，然后剩下的都是比 $u$ 小的，就是必须填入大于 $k$ 的数，然后就是上面那个柿子。

$u$ 小于 $v$ 同理：

$ dp_{u,k}=\sum C_{k-1}^{i−1}×C_{siz[u]+siz[v]−k}^{siz[u]−i}×dp_{u,i}×dp_{v,j} $

$k$ 的范围变成 $i$ 到 $i+j-1$ 。

### Code

```
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
//char buf[1<<25],*p1=buf,*p2=buf;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
template<class T>
T read(T&x){
	x=0;bool f=false;char ch=getchar();
	while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;return x;
}
int reads(char*s){
	char ch=getchar();int len=0;
	while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
	while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
	s[len]='\0';return len;
}
template<class T>
void write(T x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
template<class T>
inline void writes(T x,int l,int r){for(int i=l;i<=r;i++) putchar(x[i]);}
template<class T>
inline void write(T x,char ch){write(x),putchar(ch);}
const int N=1e2+10,MOD=1e9+7;
int C[N][N],siz[N],n,ecnt;
char s[N];
ll dp[N][N],tmp[N],ans;
void dfs(int u){
	siz[u]=1,dp[u][1]=1;
	for(int p=0;p<2;p++){
		int v=u<<1|p;
		if(v>n) continue;
		dfs(v);
		for(int i=1;i<=siz[u];i++) tmp[i]=dp[u][i],dp[u][i]=0;
		for(int i=1;i<=siz[u];i++){
			for(int j=1;j<=siz[v];j++){
			//	write(tmp[i],' '),write(dp[v][j],'\n');
				int st=0,ed=0;
				if(s[v]=='<') st=i,ed=i+j-1;
				else st=i+j,ed=i+siz[v];
				for(int k=st;k<=ed;k++){
					dp[u][k]+=tmp[i]*dp[v][j]%MOD*C[k-1][i-1]%MOD*C[siz[u]+siz[v]-k][siz[u]-i]%MOD;
					dp[u][k]%=MOD;
				}
			}
		}
		siz[u]+=siz[v];
	}
}
int main(){
	read(n),reads(s+2);
	for(int i=0;i<=n;i++){
		C[i][0]=1;
		for(int j=1;j<=n;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
	}
	dfs(1);
	for(int i=1;i<=n;i++) ans=(ans+dp[1][i])%MOD;
	write(ans,'\n');
	return 0;
}
```
时间复杂度 $O(n^3)$。

## 优化

发现：

$ dp_{u,k}=\sum C_{k-1}^{i−1}×C_{siz[u]+siz[v]−k}^{siz[u]−i}×dp_{u,i}×dp_{v,j} $

这条柿子中只涉及一个 $j$，所以改变一下遍历顺序再用前缀和优化就可以做到 $O(n^2)$。

### Code
```
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
char buf[1<<25],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
template<class T>
T read(T&x){
	x=0;bool f=false;char ch=getchar();
	while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;return x;
}
int reads(char*s){
	char ch=getchar();int len=0;
	while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
	while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
	s[len]='\0';return len;
}
template<class T>
void write(T x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
template<class T>
inline void writes(T x,int l,int r){for(int i=l;i<=r;i++) putchar(x[i]);}
template<class T>
inline void write(T x,char ch){write(x),putchar(ch);}
const int N=1e3+10,MOD=1e9+7;
struct chain_forward_star{int nxt,to,w;}edge[N<<1];
int head[N],siz[N],tmp[N],T,n,ecnt;
char s[N];
ll C[N][N],dp[N][N];
inline void add(int u,int v,int w){edge[++ecnt]={head[u],v,w},head[u]=ecnt;}
inline char furry(char Sexy_Foxy){
	if(Sexy_Foxy=='>') return '<';
	else return '>';
}
void dfs(int u,int pre){
	siz[u]=1,dp[u][1]=1;
	for(int p=0;p<2;p++){
		int v=(u<<1)|p;
		if(v>n) continue;
		dfs(v,u);
		for(int i=1;i<=siz[u];i++) tmp[i]=dp[u][i],dp[u][i]=0;
		for(int i=1;i<=siz[u];i++){
			if(s[v]=='<'){
				for(int k=i;k<i+siz[v];k++){
					dp[u][k]+=tmp[i]*(dp[v][siz[v]]-dp[v][k-i]+MOD)%MOD*C[k-1][i-1]%MOD*C[siz[u]+siz[v]-k][siz[u]-i]%MOD;
					dp[u][k]%=MOD;
				}			
			}
			else{
				for(int k=i+1;k<=i+siz[v];k++){
					dp[u][k]+=tmp[i]*dp[v][k-i]%MOD*C[k-1][i-1]%MOD*C[siz[u]+siz[v]-k][siz[u]-i]%MOD;
					dp[u][k]%=MOD;
				}
			}
		}
		siz[u]+=siz[v];
	}
	for(int i=1;i<=siz[u];i++) dp[u][i]=(dp[u][i]+dp[u][i-1])%MOD;
}
void work(){
	read(n),reads(s+2);
	memset(dp,0,sizeof(dp));
	dfs(1,0),write(dp[1][n],'\n');
}
int main(){
	for(int i=0;i<=N-10;i++){
		C[i][0]=1;
		for(int j=1;j<=N-10;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
	}
	T=1;
	while(T--) work();
	return 0;
}
```

### 思路：

看到这种树上统计点对贡献一般考虑点分治。

先对于模式串 $S$ 求出前缀的哈希数组 $h_i$，且 $\operatorname{Hash}(l,r)$ 表示 $S$ 中区间 $[l,r]$ 组成的字符串的哈希值（若 $l>r$，则 $\operatorname{Hash}(l,r)=0$）。

设当前分治重心为 $rt$，初始 $dep_{rt}=-1$，那么可以对于 $rt$ 的每棵儿子子树先 dfs 一遍，预处理出 $d_{u,0/1},f_{u,0/1},g_{u,0/1}$，分别表示：

- 从 $rt \to u$ 和从 $u \to rt$ 组成的字符串的哈希值。

- 从 $rt \to u$ 和从 $u \to rt$ 组成的字符串匹配了模式串后剩下的后缀/前缀字符串，例如有 $u \to rt$ 路径的 `SCOIAK` 被 `SCOI` 匹配后剩下的是 `AK`（只能匹配前缀），有 $rt \to u$ 路径的 `AKIOISCOI` 被 `SCOI` 匹配后剩下的是 `AKIOI`（只能匹配后缀）。

- 从 $rt \to u$ 和从 $u \to rt$ 组成的字符串匹配了模式串后剩下的后缀/前缀字符串的长度。

注意上述都不包含 $rt$ 节点的字符。

那么可以得到状态转移方程：

$$d_{u,0} = d_{fa_u,0} \times base + a_u$$

$$d_{u,1} = d_{fa_u,1} + a_u \times base^{dep_u}$$

若 $dep_u < m-1$，即当前没有到模式串的长度：

$$f_{u,0/1} = d_{u,0/1}$$

$$g_{u,0/1} = dep_u +1$$

否则当 $dep_u \ge m-1$，令 $x$ 为 $u$ 的 $m$ 级祖先， 即祖先中深度为 $dep_u-m+1$ 的点：

- 若 $x \to u$ 路径（不包含 $x$）上组成的字符串和模式串 $S$ 相等，即满足 $d_{u,0} - d_{x,0} \times base^m = h_m$：

$$f_{u,0} = f_{x,0}$$

$$g_{u,0} = g_{x,0}$$

- 否则：

$$f_{u,0} = d_{u,0}$$

$$g_{u,0} = dep_u +1$$

- 若 $u \to x$ 路径（不包含 $x$）上组成的字符串和模式串 $S$ 相等，即满足 $\frac{d_{u,1}-d_{x,1}}{base^{dep_x+1}} = h_m$，尽量避免除法，则移项为 $d_{u,1} - d_{x,1} = h_m \times base^{dep_x+1}$：

$$f_{u,1} = f_{x,1}$$

$$g_{u,1} = g_{x,1}$$

- 否则：

$$f_{u,1} = d_{u,1}$$

$$g_{u,1} = dep_u +1$$

预处理出这个，再考虑两个点 $u \to v$ 和 $v \to u$ 的贡献：

- 若是 $u \to v$，即要满足 $f_{u,1} = \operatorname{Hash}(1,g_{u,1}) \&a_{rt} = S_{g_{u,1}+1} \& f_{v,0} = \operatorname{Hash}(g_{u,1}+2,m)$。

- 若是 $v \to u$，即要满足 $f_{u,0} = \operatorname{Hash}(m-g_{u,0}+1,m) \& a_{rt} = S_{m-g_{u,0}} \& f_{v,1} = \operatorname{Hash}(1,m-g_{u,0}-1)$。

那么我们可以开两个桶 $T_1,T_2$，分别表示：

- 对于 $rt \to u$ 路径上的字符串，后缀经过模式串的匹配后剩余的前缀 $f_{u,0}$ 是 $S$ 中 $i \sim m$ 这个后缀的数量为 $T_{1,i}$。

- 对于 $u \to rt$ 路径上的字符串，前缀经过模式串的匹配后剩余的后缀 $f_{u,1}$ 是 $S$ 中 $1 \sim i$ 这个前缀的数量为 $T_{2,i}$。

那上面的我们就很好维护了。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const ll N=1000100,base=31;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll T,n,m,ans,sum,cnt,root,Max;
ll siz[N],dep[N],dis[N],id[N],g[N][2];
ull d[N][2],f[N][2],h[N],p[N];
ll T1[N],T2[N];
stack<ll> stk1,stk2;
char s[N],a[N];
vector<ll> E[N];
bool del[N];
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
void init(){
	dep[0]=-1;
	p[0]=1;
	for(int i=1;i<N;i++)
	  p[i]=p[i-1]*base;
}
ull Hash(ll l,ll r){
	if(l>r)
	  return 0;
	return h[r]-h[l-1]*p[r-l+1];
}
void getroot(ll u,ll fa){
    ll s=0;
    siz[u]=1;
    for(auto v:E[u]){
    	if(v==fa||del[v])
    	  continue;
    	getroot(v,u);
    	siz[u]+=siz[v];
		s=max(s,siz[v]); 
	}
	s=max(s,sum-siz[u]);
	if(s<Max){
		Max=s;
		root=u;
	}
}
void Get(ll u,ll s){
	root=u;
	Max=sum=s;
	getroot(u,0);
	getroot(root,0);
}
void getdis(ll u,ll fa){
	id[dep[u]+1]=u;
	dis[++cnt]=u;
	for(auto v:E[u]){
		if(v==fa||del[v])
		  continue;
		dep[v]=dep[u]+1;
		d[v][0]=d[u][0]*base+a[v];
		d[v][1]=d[u][1]+a[v]*p[dep[v]];
		if(dep[v]>=m-1){
			ll x=id[dep[v]-m+1];
			if(d[v][0]-d[x][0]*p[m]==h[m]){
				f[v][0]=f[x][0];
				g[v][0]=g[x][0];
			}
			else{
				f[v][0]=d[v][0];
				g[v][0]=dep[v]+1;
			}
			if(d[v][1]-d[x][1]==h[m]*p[dep[x]+1]){
				f[v][1]=f[x][1];
				g[v][1]=g[x][1];
			}
			else{
				f[v][1]=d[v][1];
				g[v][1]=dep[v]+1;
			}
		}
		else{
			f[v][0]=d[v][0];
			f[v][1]=d[v][1];
			g[v][0]=g[v][1]=dep[v]+1;
		}
		getdis(v,u);
	}
}
void calc(ll u){
	T1[0]=T2[0]=1;
	for(auto v:E[u]){
		if(del[v])
		  continue;
		d[v][0]=d[v][1]=f[v][0]=f[v][1]=a[v];
		g[v][0]=g[v][1]=1;
		dep[v]=0; 
		cnt=0;
		getdis(v,u);
		for(int i=1;i<=cnt;i++){
			if(g[dis[i]][0]<m&&f[dis[i]][0]==Hash(m-g[dis[i]][0]+1,m)&&a[u]==s[m-g[dis[i]][0]])
			  ans+=T1[m-g[dis[i]][0]-1];
			if(g[dis[i]][1]<m&&f[dis[i]][1]==Hash(1,g[dis[i]][1])&&a[u]==s[g[dis[i]][1]+1])
			  ans+=T2[m-g[dis[i]][1]-1];
		}
		for(int i=1;i<=cnt;i++){
			if(g[dis[i]][0]<m&&f[dis[i]][0]==Hash(m-g[dis[i]][0]+1,m)&&a[u]==s[m-g[dis[i]][0]]){
				if(!T2[g[dis[i]][0]])
				  stk2.push(g[dis[i]][0]);
				T2[g[dis[i]][0]]++;
			}
			if(g[dis[i]][1]<m&&f[dis[i]][1]==Hash(1,g[dis[i]][1])&&a[u]==s[g[dis[i]][1]+1]){
				if(!T1[g[dis[i]][1]])
				  stk1.push(g[dis[i]][1]);
				T1[g[dis[i]][1]]++;
			}
		}
	}
	while(!stk1.empty()){
		T1[stk1.top()]=0;
		stk1.pop();
	}
	while(!stk2.empty()){
		T2[stk2.top()]=0;
		stk2.pop();
	}	
}
void solve(ll u){
	calc(u);
	del[u]=1;
	for(auto v:E[u]){
		if(del[v])
		  continue;
		Get(v,siz[v]);
		solve(root);
	}
}
void solve(){
	ans=0;
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		del[i]=0;
		E[i].clear();
	}
	scanf("%s",a+1);
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	scanf("%s",s+1);
	if(m==1){
		for(int i=1;i<=n;i++)
		  if(a[i]==s[m])
		    ans++;
		write(ans);
		putchar('\n');
		return ;
	}
	for(int i=1;i<=m;i++)
	  h[i]=h[i-1]*base+s[i];
	Get(1,n);
	solve(root);
	write(ans);
	putchar('\n');
}
bool End;
int main(){
	init();
	T=read();
	while(T--)
	  solve();
	cerr<<"\n"<<abs(&Begin-&End)/1048576<<"MB";
	return 0;
}
```

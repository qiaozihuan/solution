斯拉夫恶趣味卡空间唐题。

优化建图，直接维护当前点集 $S$，扫描线即可。

考虑优化空间，当线段树底部没有节点的时候清空即可。

节点数 $\leq 3.2\times 10^6$，开 O2 加快读可以通过本题。

```cpp

#include<bits/stdc++.h>
using namespace std;
template<typename T>void in(T &n){n=0;char c=getchar();bool flag=0;for(;c<'0'||c>'9';c=getchar())if(c=='-')flag=1;for(;c>='0'&&c<='9';c=getchar())(n*=10)+=(c^48);if(flag)n=-n;}
int wlsk[45];int wltp;
template<typename T>void out(T n,char c=0){if(n==0){putchar('0');if(c)putchar(c);return;}if(n<0)putchar('-'),n=-n;while(n) wlsk[++wltp]=(n%10),n/=10;while(wltp) putchar(wlsk[wltp--]^48);if(c)putchar(c);}
const int M=3.2e6+5;
const int N=1e5+5;
int n,m;
int totn=0;
vector<int>e[M];
int deg[M];
void ae(int x,int y){
	if(!x||!y)return;
	e[x].emplace_back(y);
	deg[y]++;
}
int p[N<<2];
namespace S{
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
	int L[N<<2],R[N<<2];
	void build(int o,int l,int r){
		L[o]=l,R[o]=r,p[o]=0;
		if(l==r)return;
		build(ls,l,mid),build(rs,mid+1,r);
	}
	void ins(int o,int x){
		p[o]=0;
		int l=L[o],r=R[o];
		if(l==r){p[o]=x;return;}
		ins(x<=mid?ls:rs,x);
		if(p[ls]&&p[rs]){
			p[o]=++totn;
			ae(p[ls],p[o]),ae(p[rs],p[o]);
		}else p[o]=p[ls]+p[rs];
	}
	void del(int o,int x){
		p[o]=0;
		int l=L[o],r=R[o];
		if(l==r)return;
		del(x<=mid?ls:rs,x);
		if(p[ls]&&p[rs]){
			p[o]=++totn;
			ae(p[ls],p[o]),ae(p[rs],p[o]);
		}else p[o]=p[ls]+p[rs];
	}
	void Ae(int o,int lt,int rt,int p1){
		int l=L[o],r=R[o];
		if(!p[o])return;
		if(l>=lt&&r<=rt){
			ae(p[o],p1);
			return;
		}
		if(lt<=mid)Ae(ls,lt,rt,p1);
		if(rt >mid)Ae(rs,lt,rt,p1);
	}
#undef ls
#undef rs
#undef mid
}
vector<int>insp[N],delp[N];
vector<int>vec[N];
int X[N],Lt[N],Rt[N];
void init(){
	in(n),totn=n;
	for(int i=1;i<=n;i++)
		in(Lt[i]),in(Rt[i]);
	in(m);
	for(int nw=1,k,u;nw<=m;nw++){
		in(X[nw]),in(k);
		while(k--){
			in(u);
			vec[nw].emplace_back(u);
		}
	}
	for(int i=1;i<=n;i++){
		insp[lower_bound(X+1,X+1+m,Lt[i])-X].emplace_back(i);
		delp[upper_bound(X+1,X+1+m,Rt[i])-X].emplace_back(i);
	}
	S::build(1,1,n);
}
int que[M],hd,tl;
void work(){
	for(int nw=1;nw<=m;nw++){
		for(auto u:insp[nw])S::ins(1,u);
		for(auto u:delp[nw])S::del(1,u);
		int lst=0;
		for(auto u:vec[nw])ae(u,lst),lst=u;
		sort(vec[nw].begin(),vec[nw].end());
		int l=1;
		for(auto i:vec[nw])S::Ae(1,l,i-1,lst),l=i+1;
		S::Ae(1,l,n,lst);
	}
	hd=1,tl=0;
	for(int i=1;i<=totn;i++)
		if(!deg[i])que[++tl]=i;
	while(hd<=tl){
		int u=que[hd++];
		for(auto v:e[u])if(!(--deg[v]))que[++tl]=v;
	}
	for(int i=tl;i;i--)
		if(que[i]<=n)out(que[i],' ');
	printf("\n");
}
int main(){
	init();
	work();
	return 0;
}
```

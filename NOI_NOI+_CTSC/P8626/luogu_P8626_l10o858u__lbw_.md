建出 kruskal 重构树，问题转化为了求一个区间内模 $\equiv c\pmod k$ 的点的 lca。

用 dfn 序查 lca，预处理复杂度可以忽略。

根号分治，对于 $k\geq B$ 的情况暴力，时间复杂度 $\mathcal{O}(q\dfrac{n}B)$。

对于 $k\leq B$ 的情况，我们有 $k$ 个长为 $\dfrac{n}k$ 的数组，询问区间 lca。

我们知道查询只有 $q$ 次而序列总长为 $nB$，故采取任意预处理复杂度线性查询复杂度不高于 $\sqrt{n}$ 的数据结构均可，代码中使用 zkw 线段树。

时间复杂度在 $B=\sqrt{q}$ 时取到最小值为 $\mathcal{O}(n\sqrt{q})$。

跑的还是比较快的，预处理部分要注意空间。

```cpp
#define ll long long
using namespace std;
#define I ll
#define her1 20081214
#define IV void
#define ull unsigned long long
#define cp(x,y)memcpy(x,y,sizeof y)
#define mem(x,val)memset(x,val,sizeof x)
#define D(i,j,n)for(register int i=j;i>=n;i--)
#define E(i,now)for(register int i=first[now];i;i=G[i].nxt)
#define F(i,j,n)for(register int i=j;i<=n;i++)
#define DL(i,j,n)for(register i64 i=j;i>=n;i--)
#define EL(i,now)for(register i64 i=first[now];i;i=G[i].nxt)
#define FL(i,j,n)for(register i64 i=j;i<=n;i++)
ll read(){
	ll ans=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')ans=ans*10+c-'0',c=getchar();
	return ans*f;
}
#undef ll
using i64 = int;
#include "assert.h"
mt19937_64 rnd(her1);
#include "functional"
const i64 B = 100;
const int maxn = 5e4+5;
const int maxm = 2e5+5;
struct edge{i64 u,v,w;}e[maxm];
i64 n,m,q,fa[maxn*2],tot,val[maxn*2];
i64 find(i64 x){return fa[x]==x?x:fa[x]=find(fa[x]);}
struct Tree{
	i64 dfn[maxn*2],dft;vector<i64>G[maxn*2];
	IV add(i64 u,i64 v){G[u].push_back(v);}
	i64 Min(i64 x,i64 y){return dfn[x]<dfn[y]?x:y;}
	IV dfs(i64 u,i64 F){
		st[dfn[u]=++dft][0]=F;
		for(i64 v:G[u])dfs(v,u);
	}
	i64 st[maxn*2][22];
	IV Build(i64 rt){
		dfs(rt,0);
		F(j,1,20)F(i,1,dft-(1<<j)+1)
			st[i][j]=Min(st[i][j-1],st[i+(1<<j-1)][j-1]);
	}
	i64 LCA(i64 x,i64 y){
		if(x==y)return x;if((x=dfn[x])>(y=dfn[y]))swap(x,y);
		i64 k=__lg(y-x++);return Min(st[x][k],st[y-(1<<k)+1][k]);
	}
}tr;
struct SGT{
	i64 n;vector<i64>p;
	IV chg(i64 P,i64 v){p[P+n-1]=v;}
	IV resize(i64 N){p.resize(2*(n=N)+5);}
	IV Build(){D(i,n-1,1)p[i]=tr.LCA(p[i<<1],p[i<<1|1]);}
	i64 Q(i64 l,i64 r){
		i64 ans=0;
		auto upd=[&](i64 P){ans=!ans?P:tr.LCA(P,ans);};
		for(l+=n-1,r+=n-1;l<=r;l>>=1,r>>=1){
			if( (l&1))upd(p[l++]);
			if(!(r&1))upd(p[r--]);
		}
		return ans;
	}
}zkw[B+2][B+2];
int main(){
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);
	n=read();m=read();q=read();F(i,1,2*n-1)fa[i]=i;
	F(i,1,m)e[i].u=read(),e[i].v=read(),e[i].w=read();
	sort(e+1,e+1+m,[](edge A,edge B){return A.w<B.w;});tot=n;
	F(i,1,m){
		i64 fu=find(e[i].u),fv=find(e[i].v);if(fu==fv)continue;
		val[fa[fu]=fa[fv]=++tot]=e[i].w;tr.add(tot,fu);tr.add(tot,fv);
		// cout<<e[i].w<<' '<<e[i].u<<' '<<e[i].v<<endl;
	}
	tr.Build(tot);
	F(K,1,B){
		F(i,0,K-1)zkw[K][i].resize(n/K+5);
		F(i,1,n)zkw[K][i%K].chg((i-1)/K+1,i);//,cout<<i%K<<' '<<(i-1)/K+1<<' '<<i<<endl;
		F(i,0,K-1)zkw[K][i].Build();
		// cout<<zkw[K][1].Q(1,2)<<endl;
	}
	while(q--){
		i64 l=read(),r=read(),k=read(),c=read(),tmp=0;
		if(k>B){
			F(i,l,r)if(i%k==c){
				if(!tmp)tmp=i;
				else tmp=tr.LCA(tmp,i);
			}
		}
		else{
			while(l%k!=c)l++;while((r%k+k)%k!=c)r--;
			if(l<=r)tmp=zkw[k][c].Q((l-1)/k+1,(r-1)/k+1);
		}
		printf("%d\n",val[tmp]);
	}
	return 0;
}
```

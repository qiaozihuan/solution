对于操作一和操作三，我们用主席树来维护即可，那么我们现在来看如何维护操作二。先想想在序列上怎么做，对于 $1$ 到 $n$，$a_1 \dots a_n$ 的贡献和为
$$\sum_{i=1}^{n} a_i \times (n-i+1) \times (n-i) \div 2$$

变形一下就是
$$\dfrac{1}{2}\sum_{i=1}^{n} a_i \times i^2 +a_i \times i \times (2 \times n + 1) + a_i \times n \times (n+1)$$

容易发现，$2 \times n + 1,n \times (n+1)$ 都相当于常数，那么我们只需要维护 $a_i \times i^2,a_i \times i,a_i$ 即可。

如果把这个式子放到树上，对于路径 $u$ 到 $v$，我们将其拆成两半（$lca$ 为 $u$ 和 $v$ 的最近公共祖先）：

1. 对于任意一个 $u$ 到 $lca$ 上的节点 $x$ 所对应的 $i$ 应为 $dep_x+dep_v-2 \times dep_{lca}$。

2. 对于任意一个 $lca$ 到 $v$ 上的节点 $x$ 所对应的 $i$ 应为 $dep_v-dep_x$。

其中 $dep_x$ 代表节点 $x$ 到根节点的距离。通过这样的一个对应关系，我们就能算出每条路径的贡献和了。

代码如下：

```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define PII pair<int,int>
#define lb(i) (-i)&i
using namespace std;
typedef long long LL;
namespace IO{
    #ifdef ONLINE_JUDGE
    static char buf[4500000],*p1=buf,*p2=buf;
    #define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,4500000,stdin),p1==p2)?EOF:*p1++
    #endif
    inline int read(){
        int x=0,f=1;
        char ch=getchar();
        while(!isdigit(ch)){
            if(ch=='-') f=-f;
            ch=getchar();
        }
        while(isdigit(ch)) x=(x<<3)+(x<<1)+ch-'0',ch=getchar();
        return x*f;
    }
    template <typename T> inline void write(T x){
        if(x<0) putchar('-'),x=-x;
        if(x>9) write(x/10);
        putchar(x%10+'0');
    }
    template <typename T> inline void Write(T x){
        write(x);
        puts("");
    }
}
using namespace IO;
#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif
const int N=1e5+5,P=20160501;
struct edge{
	int v,nxt;
}e[N<<1];
struct President_Tree{
	int ls,rs;
	LL v1,v2,v3,d1,d2,tag;//v1,v2,v3 分别维护多项式里每一项的值，d1,d2 维护的是系数。
}tr[N*60];
int n,m,head[N],cnt;
int dep[N],siz[N],f[N],son[N],top[N],id[N],b[N],dfn;
int rt[N],idx,num,cur,a[N];
void add(int x,int y){
	e[++cnt]=((edge){y,head[x]});
	head[x]=cnt;
}
void dfs1(int x,int fa){
	dep[x]=dep[fa]+1,f[x]=fa,siz[x]=1;
	for(int i=head[x];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==fa) continue;
		dfs1(v,x);
		siz[x]+=siz[v];
		if(siz[v]>siz[son[x]]) son[x]=v;
	}
}
void dfs2(int x,int tp){
	top[x]=tp,id[x]=++dfn,b[dfn]=x;
	if(son[x]) dfs2(son[x],tp);
	for(int i=head[x];i;i=e[i].nxt)
		if(!id[e[i].v]) dfs2(e[i].v,e[i].v);
}
void push_up(int k,int sz){
	tr[k].v1=(tr[tr[k].ls].v1+tr[tr[k].rs].v1+tr[k].tag*sz)%P;
	tr[k].v2=(tr[tr[k].ls].v2+tr[tr[k].rs].v2+tr[k].tag*tr[k].d1)%P;
	tr[k].v3=(tr[tr[k].ls].v3+tr[tr[k].rs].v3+tr[k].tag*tr[k].d2)%P;
}
void build(int &k,int l,int r){
	k=++idx;
	if(l==r){
		int x=b[l];
		tr[k].v1=a[x],tr[k].v2=1ll*a[x]*dep[x],tr[k].v3=1ll*a[x]*dep[x]*dep[x];
		tr[k].d1=dep[x],tr[k].d2=1ll*dep[x]*dep[x];
		return;
	}
	int mid=l+r>>1;
	build(tr[k].ls,l,mid);
	build(tr[k].rs,mid+1,r);
	push_up(k,r-l+1);
	tr[k].d1=(tr[tr[k].ls].d1+tr[tr[k].rs].d1)%P;
	tr[k].d2=(tr[tr[k].ls].d2+tr[tr[k].rs].d2)%P;
}
void modify(int &x,int y,int l,int r,int L,int R,LL v){
	if(!x) tr[x=++idx]=tr[y];
	if(L==l && r==R){
		tr[x].v1=(tr[x].v1+v*(r-l+1))%P;
		tr[x].v2=(tr[x].v2+v*tr[x].d1)%P;
		tr[x].v3=(tr[x].v3+v*tr[x].d2)%P;
		tr[x].tag=(tr[x].tag+v)%P;
		return;		
	}
	int mid=l+r>>1;
	if(L>mid){
		if(tr[x].rs==tr[y].rs) tr[x].rs=0;
		modify(tr[x].rs,tr[y].rs,mid+1,r,L,R,v);
	}else if(R<=mid){
		if(tr[x].ls==tr[y].ls) tr[x].ls=0;
		modify(tr[x].ls,tr[y].ls,l,mid,L,R,v);
	}else{
		if(tr[x].ls==tr[y].ls) tr[x].ls=0;
		modify(tr[x].ls,tr[y].ls,l,mid,L,mid,v);
		if(tr[x].rs==tr[y].rs) tr[x].rs=0;
		modify(tr[x].rs,tr[y].rs,mid+1,r,mid+1,R,v);
	}
	push_up(x,r-l+1);
}
struct Qry{
	LL x,y,z;
	Qry(LL _1,LL _2,LL _3){x=_1,y=_2,z=_3;}
	friend Qry operator+(const Qry &t1,const Qry &t2){
		return Qry((t1.x+t2.x)%P,(t1.y+t2.y)%P,(t1.z+t2.z)%P);
	}
};
Qry query(int k,int l,int r,int L,int R,LL tg){
	if(L==l && r==R) return Qry((tr[k].v1+tg*(r-l+1))%P,(tr[k].v2+tg*tr[k].d1)%P,(tr[k].v3+tg*tr[k].d2)%P);
	int mid=l+r>>1;
	tg=(tg+tr[k].tag)%P;
	if(L>mid) return query(tr[k].rs,mid+1,r,L,R,tg);
	else if(R<=mid) return query(tr[k].ls,l,mid,L,R,tg);
	else return query(tr[k].ls,l,mid,L,mid,tg)+query(tr[k].rs,mid+1,r,mid+1,R,tg);
}
void update(int x,int y,int v){
	num++;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		modify(rt[num],rt[cur],1,n,id[top[x]],id[x],v);
		x=f[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	modify(rt[num],rt[cur],1,n,id[x],id[y],v);
	cur=num;
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=f[top[x]];
	}
	return dep[x]>dep[y]?y:x;
}
LL ask(int x,int y){
	int lc=lca(x,y);
	LL res=0,dp2=dep[y],dp1=(dep[y]-2*dep[lc]+P)%P;//i 的两种不同的对应。
	while(top[x]!=top[y]){
		if(dep[top[x]]>=dep[top[y]]){
			Qry t1=query(rt[cur],1,n,id[top[x]],id[x],0);
			res=(res+t1.x*(dp1*dp1%P+dp1))%P;
			res=(res+t1.y*(2*dp1+1)%P+t1.z)%P;
			x=f[top[x]];
		}else{
			Qry t1=query(rt[cur],1,n,id[top[y]],id[y],0);
			res=(res+t1.x*(dp2*dp2%P+dp2))%P;
			res=(res-t1.y*(2*dp2+1)%P+t1.z+P)%P;
			y=f[top[y]];
		}
	}
	if(dep[x]>=dep[y]){
		Qry t1=query(rt[cur],1,n,id[y],id[x],0);
		res=(res+t1.x*(dp1*dp1%P+dp1))%P;
		res=(res+t1.y*(2*dp1+1)%P+t1.z)%P;
	}else{
		Qry t1=query(rt[cur],1,n,id[x],id[y],0);
		res=(res+t1.x*(dp2*dp2%P+dp2))%P;
		res=(res-t1.y*(2*dp2+1)%P+t1.z+P)%P;
	}
	return res*10080251%P;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    n=read(),m=read();
    for(int i=1;i<n;++i){
    	int x=read(),y=read();
    	add(x,y),add(y,x);
	}
	for(int i=1;i<=n;++i) a[i]=read();
	dfs1(1,0);
	dfs2(1,1);
	build(rt[0],1,n);
	LL ans=0;
	while(m--){
		int op=read(),x=read()^ans;
		if(op==1){
			int y=read()^ans,v=read();
			update(x,y,v);
		}else if(op==2){
			int y=read()^ans;
			ans=ask(x,y);
			printf("%lld\n",ans);
		}else cur=x;
	}
    return 0;
}

```

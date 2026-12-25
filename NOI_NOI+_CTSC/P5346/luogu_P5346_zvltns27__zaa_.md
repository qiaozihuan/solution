后缀平衡树板子，如果想看后缀平衡树的可以看看[我的文章](https://zhuanlan.zhihu.com/p/716855624)。

我们发现题目中的比较方式，是先比较自己再比较它的父亲，这种比较方式非常适合我们后缀平衡树的插入时比较大小，然后我们就可以得到整个树每个位置的排名等。

然后 $1$ 操作直接输出就可以了，$2$ 操作我们只需要将每个位置的主席树接上祖先的主席树，$3$ 操作直接将 dfs 序求出来，然后利用主席树求子树第 $k$ 大。

## Code
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ls(x) (tr[x].l)
#define rs(x) (tr[x].r)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,base=999983,Mod=998244353;
const ll inf=1e16;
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
int n,m;
int s[N];
struct _Tree{
	ll v;
	int l,r,s,key;
};int fa[N];
int sa[N],rak[N];
struct SAT{
	_Tree tr[N];int rt,cnt;
	inline int chk(int x,int y){
		if(x==y) return 0;
		if(s[x]!=s[y])return (s[x]<s[y]?1:-1);
		if(fa[x]&&fa[y]&&fa[x]!=fa[y]) return (tr[fa[x]].v>tr[fa[y]].v?1:-1);
		return (x<y?1:-1);
	}
	inline void pushup(int x){
		tr[x].s=tr[ls(x)].s+tr[rs(x)].s+1;
	}
	void dfs(int x,ll l,ll r){
		tr[x].v=l+r>>1;
		if(ls(x))dfs(ls(x),l,tr[x].v-1);
		if(rs(x))dfs(rs(x),tr[x].v+1,r);
	}
	inline void zig(int &x,ll l,ll r){
		int q=ls(x);
		ls(x)=rs(q);
		rs(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
	inline void zag(int &x,ll l,ll r){
		int q=rs(x);
		rs(x)=ls(q);
		ls(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
	int merge(int x,int y){
		if(!x||!y)return x|y;
		if(tr[x].key<tr[y].key){
			rs(x)=merge(rs(x),y);
			pushup(x);
			return x;
		}
		else{
			ls(y)=merge(x,ls(y));
			pushup(y);
			return y;
		}
	}
	void ins(int &x,int p,ll l,ll r){
		if(!x){
			tr[p].l=tr[p].r=0;
			tr[p].key=rand();
			tr[p].v=(l+r)/2;
			tr[p].s=1;
			x=p;
			return ;
		}
		if(chk(x,p)>0){
			ins(ls(x),p,l,tr[x].v-1);
			pushup(x);
			if(tr[x].key>tr[ls(x)].key)
				zig(x,l,r);
		}
		else{
			ins(rs(x),p,tr[x].v+1,r);
			pushup(x);
			if(tr[x].key>tr[rs(x)].key)
				zag(x,l,r);
		}
	}
	void del(int &x,int p,ll l,ll r){
		if(!x)return;
		if(chk(x,p)==0){
			x=merge(ls(x),rs(x));
			if(x) dfs(x,l,r);
			return;
		}
		if(chk(x,p)>0)
			del(ls(x),p,l,tr[x].v-1);
		else del(rs(x),p,tr[x].v+1,r);
		pushup(x);
	}
	void getsa(int x) {
		if (!x) return;
		getsa(ls(x));
		sa[++cnt]=x;
		getsa(rs(x));
	}
}sat;
struct Tree{int l,r,s;};
struct Presistent_Tree{
	Tree tr[N*10];
	int cnt,rt[N];
	int updata(int x,int l,int r,int o){
		int p=++cnt;
		tr[p]=tr[x];tr[p].s++;
		if(l==r) return p;
		int mid=(l+r)>>1;
		if(o<=mid) ls(p)=updata(ls(x),l,mid,o);
		else rs(p)=updata(rs(x),mid+1,r,o);
		return p; 
	}
	int qry(int x,int y,int l,int r,int k){
		if(!k) return 0;
		if(l==r) return sa[l];
		int mid=(l+r)>>1,res=0;
		if(tr[ls(y)].s-tr[ls(x)].s>=k) return qry(ls(x),ls(y),l,mid,k);
		return qry(rs(x),rs(y),mid+1,r,k-(tr[ls(y)].s-tr[ls(x)].s));
	}
}t1,t2;
vector<int>q[N];
int cnt=0,bg[N],ed[N],dfn[N];
void dfs(int i){
	bg[i]=++cnt;dfn[cnt]=i;
	t2.rt[i]=t2.updata(t2.rt[fa[i]],1,n,rak[i]);
	for(auto v:q[i]){
		dfs(v);
	}ed[i]=cnt;
}
signed main(){
//	freopen("P6164_1.in","r",stdin);
//	freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read();int Q=read();
	For(i,2,n) fa[i]=read(),q[fa[i]].push_back(i);
	For(i,1,n) s[i]=read();
	For(i,1,n) sat.ins(sat.rt,i,1,inf);
	sat.getsa(sat.rt);
	For(i,1,n) rak[sa[i]]=i;
	dfs(1);
	For(i,1,n)t1.rt[i]=t1.updata(t1.rt[i-1],1,n,rak[dfn[i]]);
	while(Q--){
		int op=read(),x=read();
		if(op==1) printf("%lld\n",rak[x]);
		else{
			int k=read();
			if(op==2) printf("%lld\n",t2.qry(t2.rt[0],t2.rt[x],1,n,k));
			else printf("%lld\n",t1.qry(t1.rt[bg[x]-1],t1.rt[ed[x]],1,n,k));
		}
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```

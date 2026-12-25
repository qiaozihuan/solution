看完题目发现这应该是一道树链剖分的题目，改变武力值和换位置本质相同，可以直接通过线段树上的修改来完成，即直接删除原位置上的值，再添加修改后的值就好了。

主要是考虑怎么求前 $k$ 大的值，非常简单的做法就是直接在线段树上的每一个节点都维护一个 multiset，计算在当前节点的前 $k$ 大的数是哪些，pushup 时直接各取子结点的前 $k$ 个比较就好了。

但是这样会 T 掉，也可能是我写的常数大了，所以要寻找更快的做法。我们考虑把一些不必要的 multiset 删去，并用 vector 代替，发现只需要在线段树的叶子节点开 multiset 维护前 $k$ 大，pushup 时只需要用一个二路归并就可以算出前 $k$ 大，并保留递减性。

还有要注意的是，不要在 update 中传入重名字符 $k$，这样会导致你放入的数量不可控，并且控制放入数量时要保证数量正确，不然就只剩 `55pts` 了。
```cpp
#include<bits/stdc++.h>
// #define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
// #define faster 1
#define pl p<<1
#define pr p<<1|1
using namespace std;
namespace lry{
	char buf[MAXSIZE],*p1=buf,*p2=buf;
	char pbuf[MAXSIZE],*pp=pbuf;
	inline int gc(){
		#if faster
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		#else
			return getchar();
		#endif
	}
	inline void pc(const char &c){
		#if faster
			if(pp-pbuf==MAXSIZE) fwrite(pbuf,1,MAXSIZE,stdout),pp=pbuf;*pp++=c;
		#else
			putchar(c);
		#endif
	}
	inline bool blank(const char x){return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
	inline void read(double &rdx){double t=0;int x=0,s=0,f=1;char c;do c=gc();while(!isdigit(c)&&c!='-'&&c!='.');if (c=='-')f=-1,c=gc();while(isdigit(c)&&c!='.')x=(c^48)+(x<<1)+(x<<3),c=gc();if(c=='.')c=gc();else{rdx=x*f;return;}while(c>='0'&&c<='9')t=t*10+(c^48),s=-~s,c=gc();while(s--)t/=10;rdx=(x+t)*f;}
	inline void read(string &x){x="";char a=gc();for(;blank(a)&&(a^-1);a=gc());for(;!blank(a)&&(a^-1);a=gc())x+=a;}
	inline void read(char &x){char a=gc();for(;blank(a)&&(a^-1);a=gc());if(!blank(a)&&(a^-1))x=gc();}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	template<typename t,typename ...T> inline void read(t &x,T&...y){read(x),read(y...);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	inline void write(const char *x){fputs(x,stdout);}
	inline void write(const string &x){fputs(x.c_str(),stdout);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
	inline void writeln(string x){write(x),pc('\n');}
	inline void writetr(string x){write(x),pc(' ');}
	template<typename t,typename ...T> inline void write(t x,T...y){write(x),write(y...);}
}
using namespace lry;
constexpr int N=40000+10,inf=0x3f3f3f3f3f3f3f3f,mod=1000000007;
int n,q,k,m,a[N],w[N];
int fa[N],dep[N],top[N],dfn[N],nfd[N],sz[N],son[N],tot;
vector<int> G[N],nd[N];
inline void dfs1(int x,int f){
	fa[x]=f; sz[x]=1; dep[x]=dep[f]+1;
	for(int y:G[x]){
		if(y==f) continue;
		dfs1(y,x);
		sz[x]+=sz[y];
		if(sz[son[x]]<sz[y]) son[x]=y;
	}
}
inline void dfs2(int x,int tp){
	top[x]=tp; dfn[x]=++tot; nfd[tot]=x;
	if(son[x]) dfs2(son[x],tp);
	for(int y:G[x]){
		if(y==fa[x]||y==son[x]) continue;
		dfs2(y,y);
	}
}
vector<int> tr[N<<2];
multiset<int,greater<int>> tree[N<<2];
inline vector<int> operator+(vector<int> x,vector<int> y){
	vector<int> tmp;
	int p1=0,p2=0,cnt=0;
	while(p1<x.size()&&p2<y.size()&&cnt<k){
		if(x[p1]>y[p2]) tmp.push_back(x[p1]),p1++;
		else tmp.push_back(y[p2]),p2++;
		cnt++;
	}
	while(p1<x.size()&&cnt<k) tmp.push_back(x[p1]),p1++,cnt++;
	while(p2<y.size()&&cnt<k) tmp.push_back(y[p2]),p2++,cnt++;
	return tmp;
}
inline void pushup(int p){tr[p]=tr[pl]+tr[pr];}
inline void build(int p,int L,int R){
	if(L==R){
		for(int x:nd[nfd[L]]) tree[p].insert(x);
		tr[p].clear();
		int cnt=0;
		for(auto it=tree[p].begin();it!=tree[p].end()&&cnt<k;it++){
			cnt++; tr[p].push_back(*it);
		}
		return;
	}
	int mid=(L+R)>>1;
	build(pl,L,mid); build(pr,mid+1,R);
	pushup(p);
}
inline void del(int p,int L,int R,int x,int val){
	if(L==R){
		tree[p].erase(tree[p].find(val));
		tr[p].clear();
		int cnt=0;
		for(auto it=tree[p].begin();it!=tree[p].end()&&cnt<k;it++){
			cnt++; tr[p].push_back(*it);
		}
		return;
	}
	int mid=(L+R)>>1;
	if(x<=mid) del(pl,L,mid,x,val);
	else del(pr,mid+1,R,x,val);
	pushup(p);
}
inline void add(int p,int L,int R,int x,int val){
	if(L==R){
		tree[p].insert(val);
		tr[p].clear();
		int cnt=0;
		for(auto it=tree[p].begin();it!=tree[p].end()&&cnt<k;it++){
			cnt++; tr[p].push_back(*it);
		}
		return;
	}
	int mid=(L+R)>>1;
	if(x<=mid) add(pl,L,mid,x,val);
	else add(pr,mid+1,R,x,val);
	pushup(p);
}
inline vector<int> query(int p,int L,int R,int l,int r){
	if(l<=L&&R<=r) return tr[p];
	int mid=(L+R)>>1;
	vector<int> res;
	if(l<=mid) res=res+query(pl,L,mid,l,r);
	if(r>mid) res=res+query(pr,mid+1,R,l,r);
	return res;
}
inline vector<int> query(int x,int y){
	vector<int> res;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		res=res+query(1,1,n,dfn[top[x]],dfn[x]);
		x=fa[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y);
	res=res+query(1,1,n,dfn[y],dfn[x]);
	return res;
}
signed main(){
	read(n);
	for(int i=1,x,y;i<n;i++){
		read(x,y);
		G[x].push_back(y);
		G[y].push_back(x);
	}
	dfs1(1,0); dfs2(1,1);
	read(m);
	for(int i=1;i<=m;i++) read(w[i],a[i]),nd[a[i]].push_back(w[i]);
	read(q,k);
	build(1,1,n);
	while(q--){
		int opt,x,y;
		read(opt,x,y);
		if(opt==1){
			vector<int> tmp=query(x,y);
			bool flag=1;
			for(auto x:tmp) writetr(x),flag=0;
			if(flag) puts("-1");
			else puts("");
		}else if(opt==2){
			del(1,1,n,dfn[a[x]],w[x]); add(1,1,n,dfn[y],w[x]);
			a[x]=y;
		}else{
			del(1,1,n,dfn[a[x]],w[x]); add(1,1,n,dfn[a[x]],y);
			w[x]=y;
		}
	}
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```

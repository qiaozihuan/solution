怎么没有我这个好写的 $O(n \log n)$ 做法，差评！！！

## 题目分析

注意到矩形要么包含要么不交，因此可以考虑建出一棵表示矩形间的包含关系，这样加点的时候只要在包含它的最小矩形处考虑贡献就行了。

考虑怎么建出这棵树。矩形问题直接扫描线。具体地，维护一棵线段树维护当前每个位置上一个矩形的编号，在加入一个矩形时查询这个矩形任意一点位置上上一个矩形的编号就行了，然后区间推平成当前矩形的编号，当扫到这个矩形的末端时就撤销回上一个矩形的编号。并且同时求出每个颜色在哪些最低的位置会向上产生贡献。

然后考虑求答案。对于每个颜色分别考虑。我们已经求得了一些点使得只有这些点上面的点需要 +1，并且对于所有颜色总点数是 $m$，这启发我们建出虚树。但我们不需要真的建出虚树，直接进行树上差分，将每个点处 +1，将点按 dfn 序排序后在相邻两个点的 lca 处 -1。结合虚树建法可知这是对的。

时间复杂度 $O(n \log n)$。

## AC Code

```cpp
// 571247
#include<bits/stdc++.h>
//#include<bits/extc++.h>
//bool Mst;
using namespace std;
namespace wyzfastio
{
//#define usefio
#ifdef usefio
	namespace __getchar{const int bufsize=1<<20;char buf[bufsize<<1],*p1=buf,*p2=buf;inline char getchar(){return (p1==p2&&(p2=(p1=buf)+fread(buf,1,bufsize,stdin),p1==p2))?EOF:(*p1++);}}using __getchar::getchar;
	namespace __putchar{const int bufsize=1<<20;char buf[bufsize<<1],*p=buf;inline void putchar(const char ch){if(p-buf==bufsize) fwrite(buf,1,bufsize,stdout),p=buf;*p++=ch;}inline void flush(){fwrite(buf,1,p-buf,stdout);}}using __putchar::putchar;using __putchar::flush;
	namespace __flusher{struct Flusher{Flusher(){}~Flusher(){flush();}}flusher;}
#endif
	/*---input---*/
	inline void read(unsigned long long &x){char ch=getchar();unsigned long long res=0;while(ch<'0'||ch>'9')ch=getchar();while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res;}
	inline void read(unsigned int &x){char ch=getchar();unsigned int res=0;while(ch<'0'||ch>'9')ch=getchar();while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res;}
	inline void read(long long &x){char ch=getchar();long long f=1;unsigned long long res=0;while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res*f;}
	inline void read(int &x){char ch=getchar();int f=1;unsigned res=0;while(ch<'0'||ch>'9'){if(ch=='-')f=-f;;ch=getchar();}while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res*f;}
	inline void read(char &s){s=getchar();while(s==' '||s=='\n'||s=='\r') s=getchar();}
	inline int read(char *s){int i=0;char ch=getchar();while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();while(!(ch==' '||ch=='\n'||ch=='\r'||ch==EOF)) s[++i]=ch,ch=getchar();s[i+1]='\0';return i;}
	inline void read(std::string &s){char ch=getchar();s.clear();while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();while(!(ch==' '||ch=='\n'||ch=='\r'||ch==EOF)) s.push_back(ch),ch=getchar();}
	template<typename _Tp,typename ...Args>inline void read(_Tp &x,Args &...args){read(x),read(args...);}
	/*---output---*/
	inline void write(const unsigned long long x){if(x<10) putchar(x+'0');else write(x/10),putchar(x%10+'0');}
	inline void write(const long long x){unsigned long long t=x;if(x<0)putchar('-'),t=-x;write(t);}
	inline void write(const unsigned int x){if(x<10) putchar(x+'0');else write(x/10),putchar(x%10+'0');}
	inline void write(const int x){unsigned int t=x;if(x<0)putchar('-'),t=-x;write(t);}
	inline void write(const char x){putchar(x);}
	inline void write(const char *s){while(*s!='\0'&&*s!=EOF)putchar(*s),s++;}
	template<typename _Tp,typename ...Args>inline void write(_Tp x,Args ...args){write(x),write(args...);}
}
using namespace wyzfastio;
using ll=long long;
using ld=long double;
//#define int ll
using pii=pair<int,int>;
const int N=3e5+5;
int t[N<<2];
inline int ls(int id){return id<<1;}
inline int rs(int id){return id<<1|1;}
inline void upd(int id,int x){t[id]=x;}
inline void push_down(int id)
{
	if(t[id]==-1) return;
	upd(ls(id),t[id]),upd(rs(id),t[id]),t[id]=-1;
}
inline void build(int id,int nl,int nr)
{
	t[id]=-1;
	if(nl==nr) return t[id]=0,void();
	int m=(nl+nr)>>1;
	build(ls(id),nl,m),build(rs(id),m+1,nr);
}
inline void update(int l,int r,int x,int id,int nl,int nr)
{
	if(l<=nl&&r>=nr) return upd(id,x),void();
	push_down(id);
	int m=(nl+nr)>>1;
	if(l<=m) update(l,r,x,ls(id),nl,m);
	if(r>m) update(l,r,x,rs(id),m+1,nr);
}
inline int query(int s,int id,int nl,int nr)
{
	if(nl==nr) return t[id];
	push_down(id);
	int m=(nl+nr)>>1;
	if(s<=m) return query(s,ls(id),nl,m);
	else return query(s,rs(id),m+1,nr);
}
int fa[N],a[N],b[N],c[N],d[N],x[N],y[N],k[N],ans[N],siz[N],hson[N],dep[N],top[N],dfn[N],dcnt;
vector<int> in[N],out[N],g[N],add[N],vec[N];
void dfs1(int u)
{
	siz[u]=1,hson[u]=-1;
	for(int v:g[u])
	{
		dep[v]=dep[u]+1,dfs1(v),siz[u]+=siz[v];
		if(hson[u]==-1||siz[hson[u]]<siz[v]) hson[u]=v;
	}
}
void dfs2(int u,int tp)
{
	top[u]=tp,dfn[u]=++dcnt;
	if(hson[u]==-1) return;
	dfs2(hson[u],tp);
	for(int v:g[u]) if(v!=hson[u]) dfs2(v,v);
}
int lca(int u,int v)
{
	while(top[u]!=top[v])
	{
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v]) swap(u,v);
	return u;
}
void solve(int x)
{
	vector<int> v=vec[x];
	sort(v.begin(),v.end(),[&](int x,int y){return dfn[x]<dfn[y];});
	for(int i=1,sz=(int)v.size();i<sz;i++) ans[lca(v[i-1],v[i])]--;
	for(int u:vec[x]) ans[u]++;
}
void dfs(int u)
{
	for(int v:g[u]) dfs(v),ans[u]+=ans[v];
}
//bool Med;
signed main()
{
//	cerr<<"Memory Size: "<<abs((&Med)-(&Mst))/1024.0/1024<<" MB\n";
//	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
	vector<int> lshx,lshy,lshk;
	int n,m;
	read(n,m);
#define all(x) x.begin(),x.end()
#define allin 1,1,(int)lshy.size()
	for(int i=1;i<=n;i++) read(a[i],b[i],c[i],d[i]),lshx.push_back(a[i]),lshx.push_back(c[i]),lshy.push_back(b[i]),lshy.push_back(d[i]);
	for(int i=1;i<=m;i++) read(x[i],y[i],k[i]),lshx.push_back(x[i]),lshy.push_back(y[i]),lshk.push_back(k[i]);
	sort(all(lshx)),lshx.erase(unique(all(lshx)),lshx.end());
	sort(all(lshy)),lshy.erase(unique(all(lshy)),lshy.end());
	sort(all(lshk)),lshk.erase(unique(all(lshk)),lshk.end());
	for(int i=1;i<=n;i++) a[i]=lower_bound(all(lshx),a[i])-lshx.begin(),b[i]=lower_bound(all(lshy),b[i])-lshy.begin(),c[i]=lower_bound(all(lshx),c[i])-lshx.begin(),d[i]=lower_bound(all(lshy),d[i])-lshy.begin();
	for(int i=1;i<=m;i++) x[i]=lower_bound(all(lshx),x[i])-lshx.begin(),y[i]=lower_bound(all(lshy),y[i])-lshy.begin(),k[i]=lower_bound(all(lshk),k[i])-lshk.begin();
	for(int i=1;i<=n;i++) a[i]++,b[i]++,c[i]++,d[i]++,in[a[i]].push_back(i),out[c[i]].push_back(i);
	for(int i=1;i<=m;i++) x[i]++,y[i]++,k[i]++,add[x[i]].push_back(i);
//	for(int i=1;i<=n;i++) write(a[i],' ',b[i],' ',c[i],' ',d[i],'\n');
//	for(int i=1;i<=m;i++) write(x[i],' ',y[i],' ',k[i],'\n');
	for(int i=1;i<=(int)lshx.size();i++)
	{
		for(int id:in[i]) fa[id]=query(b[id],allin),g[fa[id]].push_back(id),update(b[id],d[id],id,allin);
		for(int id:add[i]) vec[k[id]].push_back(query(y[id],allin));
		for(int id:out[i]) update(b[id],d[id],fa[id],allin);
	}
	dfs1(0),dfs2(0,0);
	for(int i=1;i<=(int)lshk.size();i++) solve(i);
	dfs(0);
	for(int i=1;i<=n;i++) write(ans[i],'\n');
	return 0;
}
```

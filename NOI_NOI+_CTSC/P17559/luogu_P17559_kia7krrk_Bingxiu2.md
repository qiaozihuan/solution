思维难度橙，代码难度一坨，不过写完 4.59KB 没自测过一遍过了确实挺爽的（

---

首先，根据一个结点是重心当且仅当其把树分成若干棵大小不超过原树一半的子树的性质，反证法容易得到：
- 若原树只有一个重心，则操作后重心不变；
- 若原树有两个重心，则操作后仍有两个重心。

于是如果两棵树重心个数不同，则一定无解。

下面对重心个数分类讨论。

# 1. 若有一个重心
容易发现重心的每棵子树独立，每次操作就是把一棵子树到重心的边断掉，再换个结点作为子树的根挂上去。

于是树哈希判一下子树旋转后是否能对应就行了。

如果不行就无解，否则就递归找对应关系。

操作次数不超过 $\frac{n-1}{3}$。

# 2. 若有两个重心
这时一定有解。

首先假装把两个重心之间的边断掉，两个连通块分别求解。

此时可以类似第一种情况借助另一个重心将需要作为操作中的 $u$ 的点扔到重心的位置来无视 $u$ 是重心的限制，每次 $(u,v) \to (u,w)$ 的操作需要不超过两次题目给定的操作。

考虑从上往下递归，递归时如果第一棵树的某个结点的儿子比第二棵树上对应结点的儿子少，那么一定能找到另一个结点儿子多了，利用上述操作换父亲即可。

总操作次数不超过 $2\left(2\left(\frac n2-2\right)+1\right)=2n-6$。

---

时间复杂度 $O(\sum n \log n)$，可以通过哈希表替代排序变为 $O(\sum n)$；空间复杂度 $O(n)$。

这题出的这么好，建议下次别出了。

开完题不到五分钟就会了，代码总共写了三个多小时。

:::info[[AC 记录](https://www.luogu.com.cn/record/300494620)]
AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ll;
typedef vector<int> vi;
struct HSH{ll u,v;int a,b,x;inline bool operator<(const HSH &other) const{return !b?(other.b?1:u<other.u):(!other.b?0:u!=other.u?u<other.u:v<other.v);}inline bool operator==(const HSH &other) const{return u==other.u&&v==other.v&&(!!b)==(!!other.b);}};
struct _HSH{ll v;int id;inline bool operator<(const _HSH &other) const{return v<other.v;}};
const ll C=0xa7f9b8324cda2393ull;
int t,n,u,v,F,G,_o,fa[500009],fa2[500009],sz[500009],P[500009];
ll U[500009],V[500009];
vi f,g,e[500009],a[500009],b[500009],c[500009],d[500009];
vector<HSH> S,T;
bool vst[500009],vst2[500009],vst3[500009],vst4[500009];
queue<int> _u,_v,_w,l;
inline void dfs(vi *a,vi &f,int n,int x){
	int r=0;
	vst[x]=1,sz[x]=1;
	for(int &i:a[x]) if(!vst[i]) dfs(a,f,n,i),sz[x]+=sz[i],r=max(r,sz[i]);
	if(r*2<=n&&(n-sz[x])*2<=n) f.push_back(x);
}
inline vi gt(vi *a,int n){vi f;memset(vst,0,n+5),dfs(a,f,n,1);return f;}
inline ll hsh(ll x){x^=x>>15,x^=x<<19;return x;}
inline ll gthsh(vi *a,int x,int h){
	ll r=C;
	vst2[x]=1;
	for(int &i:a[x]) if(i!=h&&!vst2[i]) r+=hsh(gthsh(a,i,h));
	return r;
}
inline HSH hsh(vi *a,int x,int n){
	vi r;
	dfs(a,r,n,x);
	if(r.size()==1){return (HSH){gthsh(a,r[0],0),0,r[0],0,x};}
	ll u=gthsh(a,r[0],r[1]),v=gthsh(a,r[1],r[0]);
	if(u>v) return (HSH){v,u,r[1],r[0],x};
	else return (HSH){u,v,r[0],r[1],x};
}
inline int gtsz(vi *a,int x){
	int r=1;
	vst3[x]=1;
	for(int &i:a[x]) if(!vst3[i]) r+=gtsz(a,i);
	return r;
}
inline void chk(vi *a,vector<HSH> &S,int g,int n){
	S.clear(),memset(vst,0,n+5),memset(vst2,0,n+5),memset(vst3,0,n+5),vst[g]=vst2[g]=vst3[g]=1;
	for(int &i:a[g]) S.push_back(hsh(a,i,gtsz(a,i)));
	sort(S.begin(),S.end());
}
inline void gthsh2(vi *a,bool *vst,int x,ll *U){
	vst[x]=1,U[x]=C;
	for(int &i:a[x]) if(!vst[i]) gthsh2(a,vst,i,U),U[x]+=hsh(U[i]);
}
inline int gtp(vi *a,vi *b,bool *vst,bool *vst2,int g,int h,ll *U,ll *V,int X){
	P[g]=h,vst[g]=vst2[h]=1;
	int res=(h==X?g:0);
	vector<_HSH> u,v;
	for(int &i:a[g]) if(!vst[i]) u.push_back((_HSH){U[i],i});
	for(int &i:b[h]) if(!vst2[i]) v.push_back((_HSH){V[i],i});
	sort(u.begin(),u.end()),sort(v.begin(),v.end());
	for(int i=0;i<u.size();++i) res|=gtp(a,b,vst,vst2,u[i].id,v[i].id,U,V,X);
	return res;
}
inline int solve(vi *a,vi *b,int g,int h,int X){return gthsh2(a,vst,g,U),gthsh2(b,vst2,h,V),gtp(a,b,vst3,vst4,g,h,U,V,X);}
inline void dfs2(vi *a,vi *c,int *fa,int x,int h){
	vst[x]=1;
	for(int &i:a[x]) if(i!=h&&!vst[i]) c[x].push_back(i),fa[i]=x,dfs2(a,c,fa,i,h);
}
inline void chk2(int g,int h){
	if(c[g].size()>d[h].size()) for(int i=d[h].size();i<c[g].size();++i) l.push(c[g][i]);
	for(int i=0,_=min(c[g].size(),d[h].size());i<_;++i) chk2(c[g][i],d[h][i]);
}
inline void dfs3(int g,int G,int h){
	P[g]=h;
	if(c[g].size()<d[h].size()) for(int i=c[g].size();i<d[h].size();++i){
		int u=l.front();
		if(_o!=u) _u.push(G),_v.push(_o),_w.push(u),_o=u;
		l.pop(),c[g].push_back(u),_u.push(u),_v.push(fa[u]),_w.push(g),chk2(u,d[h][i]);
	}
	for(int i=0;i<d[h].size();++i) dfs3(c[g][i],G,d[h][i]);
}
inline void solve2(int g,int G,int h,int H){
	memset(vst,0,n+5),dfs2(a,c,fa,g,G),memset(vst,0,n+5),dfs2(b,d,fa2,h,H),chk2(g,h),_o=g,dfs3(g,G,h);
	if(_o!=g) _u.push(G),_v.push(_o),_w.push(g);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t;
	while(t--){
		cin>>n;
		for(int i=1;i<=n;++i) a[i].clear(),b[i].clear(),c[i].clear(),d[i].clear(),fa[i]=fa2[i]=0;
		for(int i=1;i<n;++i) cin>>u>>v,a[u].push_back(v),a[v].push_back(u);
		for(int i=1;i<n;++i) cin>>u>>v,b[u].push_back(v),b[v].push_back(u);
		f=gt(a,n),g=gt(b,n);
		if(f.size()!=g.size()){cout<<"No\n";continue;}
		if(f.size()==1){
			F=f[0],G=g[0];
			if(a[F].size()!=b[G].size()){cout<<"No\n";continue;}
			chk(a,S,F,n),chk(b,T,G,n);
			bool flag=1;
			for(int i=0;i<S.size();++i) if(!(S[i]==T[i])){flag=0;break;}
			if(!flag){cout<<"No\n";continue;}
			cout<<"Yes\n";
			memset(vst,0,sizeof(vst)),memset(vst2,0,sizeof(vst2)),memset(vst3,0,sizeof(vst3)),memset(vst4,0,sizeof(vst4)),vst[F]=vst2[G]=vst3[F]=vst4[G]=1,P[F]=G;
			for(int i=0;i<S.size();++i){
				int z=solve(a,b,S[i].a,T[i].a,T[i].x);
				if(z!=S[i].x) _u.push(F),_v.push(S[i].x),_w.push(z);
			}
			cout<<_u.size()<<"\n";
			while(!_u.empty()) cout<<_u.front()<<" "<<_v.front()<<" "<<_w.front()<<"\n",_u.pop(),_v.pop(),_w.pop();
			for(int i=1;i<=n;++i) cout<<P[i]<<" ";
			cout<<"\n";
		}
		else{
			cout<<"Yes\n";
			solve2(f[0],f[1],g[0],g[1]),solve2(f[1],f[0],g[1],g[0]);
			cout<<_u.size()<<"\n";
			while(!_u.empty()) cout<<_u.front()<<" "<<_v.front()<<" "<<_w.front()<<"\n",_u.pop(),_v.pop(),_w.pop();
			for(int i=1;i<=n;++i) cout<<P[i]<<" ";
			cout<<"\n";
		}
	}
	return 0;
}
```

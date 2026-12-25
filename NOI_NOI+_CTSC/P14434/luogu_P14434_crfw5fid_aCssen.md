### Solution

注意边只能连接两个城市，所以可能的边只有 $n^2$ 条。

考虑答案怎么求，首先题目条件是一个最小生成森林，对于原图上的一个联通块对应的最小生成树，我们仍然可以将其割开，只是每割开一次就会增加一个联通块，要新建一座机场。

也就是说，我们求出原图的最小生成森林后，每次可以选择割开一条边，这样要额外花费 $B$ 的代价，但是节约了这条边的代价。所以，只需要求出最小生成森林的所有边权，二分出第一个 $\ge B$ 的边权并将后面全部替换为 $B$ 即可，当然还要考虑 $H$ 的限制，会优先断前 $H$ 大的边。

接下来的问题是求最小生成树，如果没有矩形的限制，容易发现每个点只需要连接同行同列相邻的点即可，这样能表出所有的边（任意一条边都可以拆成相邻段）。

考虑加上矩形限制后，以同一行的边为例，可能的限制形态只有列编号相邻的两个点之间存在包含这一行的矩形。如果存在的话当前点不可能和同行前面的任何点连边，都会经过这个矩形，否则仍然只需要连相邻的边，首先一段可以连的边不能连了想必是受阻了，而这一段相邻的边一定还可以表出，因为她们之间的限制是最少的。

还是以同行为例，现在在第 $i$ 行，相邻点坐标分别是 $(i,y_1),(i,y_2)$，我们就需要判断是否存在矩形 $(P_j,Q_j,R_j,S_j)=(l_1,l_2,r_1,r_2)$，使得 $l_1 \le i \le r_1,y_1<l_2\le r_2<y_2$。这是二维限制问题，考虑扫描线 + DS 维护。

此时是对行扫描线，一个矩形会在 $l_1$ 处加入区间 $[l_2,r_2]$ 并在 $r_1+1$ 处删除。问题转化为加入删除区间，判断有没有区间被当前区间包含。由于不存在包含点的矩形，可以将包含改写为有交。离散化后坐标不大，那么只需要实现区间 $+1,-1$，判断区间是否全是 $0$ 即区间求 $\max$ 即可，线段树维护。列同理。

离散化的数组要开足。时间复杂度 $\mathcal{O}((N+M)\log (N+M)+(N+C)\log N)$。
### Code
```cpp
#include<bits/stdc++.h>
#define file(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout);
using namespace std;
typedef long long ll;
namespace FastIO{
	template<typename T=int> T read(){
		T x=0;int f=1;char c=getchar();
		while(!isdigit(c)){if(c=='-') f=~f+1;c=getchar();}
		while(isdigit(c)){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
		return x*f;
	}
	template<typename T>void write(T x){
		if(x<0){putchar('-');x=-x;}
		if(x>9) write(x/10);
		putchar(x%10+'0');
	}
	template<typename T>void Write(T x,char c='\n'){write(x);putchar(c);}
}
using namespace FastIO;
const int maxn=2e5+5;
const int maxm=6e5+5;
int t[maxm<<2],tag[maxm<<2],raw1[maxm],raw2[maxm],f[maxn],X[maxn],Y[maxn],L1[maxn],R1[maxn],L2[maxn],R2[maxn];
vector<int>P[maxm],M[maxm];
ll S[maxn];
struct Node{int u,v,w;};
int get(int x){
	return f[x]==x?x:f[x]=get(f[x]);
}
void pushtag(int p,int len,int v){
	t[p]+=v,tag[p]+=v;
}
void pushdown(int l,int r,int p){
	if(!tag[p]) return;
	int mid=l+r>>1;
	pushtag(p<<1,mid-l+1,tag[p]);
	pushtag(p<<1|1,r-mid,tag[p]);
	tag[p]=0;
}
void update(int x,int y,int l,int r,int p,int v){
	if(x<=l&&r<=y) return pushtag(p,r-l+1,v),void();
	int mid=l+r>>1;pushdown(l,r,p);
	if(x<=mid) update(x,y,l,mid,p<<1,v);
	if(y>mid) update(x,y,mid+1,r,p<<1|1,v);
	t[p]=max(t[p<<1],t[p<<1|1]);
}
int Query(int x,int y,int l,int r,int p){
	if(x<=l&&r<=y) return t[p];
	int mid=l+r>>1,ans=0;pushdown(l,r,p);
	if(x<=mid) ans=max(ans,Query(x,y,l,mid,p<<1));
	if(y>mid) ans=max(ans,Query(x,y,mid+1,r,p<<1|1));
	return ans;
}
void Yorushika(){
	int n=read(),m=read(),Q=read();
	for(int i=1;i<=n;i++) X[i]=read(),Y[i]=read();
	for(int i=1;i<=m;i++) L1[i]=read(),L2[i]=read(),R1[i]=read(),R2[i]=read();
	int len1=0,len2=0;
	for(int i=1;i<=n;i++) raw1[++len1]=X[i],raw2[++len2]=Y[i];
	for(int i=1;i<=m;i++) raw1[++len1]=L1[i],raw1[++len1]=R1[i];
	for(int i=1;i<=m;i++) raw2[++len2]=L2[i],raw2[++len2]=R2[i];
	sort(raw1+1,raw1+len1+1),sort(raw2+1,raw2+len2+1);
	len1=unique(raw1+1,raw1+len1+1)-raw1-1;
	len2=unique(raw2+1,raw2+len2+1)-raw2-1;
	for(int i=1;i<=n;i++) X[i]=lower_bound(raw1+1,raw1+len1+1,X[i])-raw1;
	for(int i=1;i<=n;i++) Y[i]=lower_bound(raw2+1,raw2+len2+1,Y[i])-raw2;
	for(int i=1;i<=m;i++) L1[i]=lower_bound(raw1+1,raw1+len1+1,L1[i])-raw1;
	for(int i=1;i<=m;i++) R1[i]=lower_bound(raw1+1,raw1+len1+1,R1[i])-raw1;
	for(int i=1;i<=m;i++) L2[i]=lower_bound(raw2+1,raw2+len2+1,L2[i])-raw2;
	for(int i=1;i<=m;i++) R2[i]=lower_bound(raw2+1,raw2+len2+1,R2[i])-raw2;
	vector<Node>e;
	for(int i=1;i<=n;i++) P[X[i]].push_back(i);
	for(int i=1;i<=m;i++) M[L1[i]].push_back(i),M[R1[i]+1].push_back(-i);
	for(int i=1;i<=len1;i++){
		sort(P[i].begin(),P[i].end(),[](int A,int B){return Y[A]<Y[B];});
		for(int id:M[i]){
			if(id>0) update(L2[id],R2[id],1,len2,1,1);
			else update(L2[-id],R2[-id],1,len2,1,-1);
		}
		for(int j=0;j+1<P[i].size();j++){
			if(Query(Y[P[i][j]],Y[P[i][j+1]],1,len2,1)) continue;
			e.push_back((Node){P[i][j],P[i][j+1],raw2[Y[P[i][j+1]]]-raw2[Y[P[i][j]]]});
		}
	}
	for(int i=1;i<=len1;i++) P[i].clear(),M[i].clear();
	for(int i=1;i<=4*len2;i++) t[i]=tag[i]=0;
	for(int i=1;i<=n;i++) P[Y[i]].push_back(i);
	for(int i=1;i<=m;i++) M[L2[i]].push_back(i),M[R2[i]+1].push_back(-i);
	for(int i=1;i<=len2;i++){
		sort(P[i].begin(),P[i].end(),[](int A,int B){return X[A]<X[B];});
		for(int id:M[i]){
			if(id>0) update(L1[id],R1[id],1,len1,1,1);
			else update(L1[-id],R1[-id],1,len1,1,-1);
		}
		for(int j=0;j+1<P[i].size();j++){
			if(Query(X[P[i][j]],X[P[i][j+1]],1,len1,1)) continue;
			e.push_back((Node){P[i][j],P[i][j+1],raw1[X[P[i][j+1]]]-raw1[X[P[i][j]]]});
		}
	}
	vector<int>E;int now=0;
	for(int i=1;i<=n;i++) f[i]=i;
	sort(e.begin(),e.end(),[](auto A,auto B){return A.w<B.w;});
	for(auto [u,v,w]:e){
		u=get(u),v=get(v);
		if(u!=v) f[u]=v,now++,E.push_back(w);
	}
	for(int i=1;i<=now;i++) S[i]=S[i-1]+E[i-1];
	while(Q--){
		int B=read(),H=read();
		if(H<n-now){Write(-1);continue;}
		H-=(n-now);
		int p=lower_bound(E.begin(),E.end(),B)-E.begin()+1;
		p=max(p,now-H+1);
		Write(S[p-1]+1ll*(now-p+1)*B+1ll*(n-now)*B);
	}
}
int main(){
	int Tc=1;
	while(Tc--) Yorushika();
	return 0;
}
```

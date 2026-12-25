矩阵求不同的颜色个数，但是值域只有 $n$，容易想到 bitset，于是我们就把问题转化为了三维数点。

由于没有修改，我们上传统维护矩阵查的数据结构意义不大，考虑直接离线上个猫树分治。

设 $solve(l,r,Q)$ 表示处理 $l\sim r$ 行，当前要处理的询问的集合为 $Q$。设 $mid=\left \lfloor \frac{l+r}{2} \right \rfloor $，考虑将 $Q$ 中跨过 $mid$ 的拿出来算，其他的递归进 $solve(l,mid),solve(mid+1,r)$ 即可。

但是用线段树维护 bitset 那里时间复杂度比较大，考虑底层分块一下就完美了。

时间复杂度 $O(n^2\log n\log \frac{n}{w}+\frac{qn\log n}{w})$，实际上最大点跑了 $1.2$ 秒。

```cpp
#include<bits/stdc++.h>
using namespace std;
int plen,ptop,pstk[40];
char rdc[1<<20],out[1<<20],*rS,*rT;
#define gc() (rS==rT?rT=(rS=rdc)+fread(rdc,1,1<<20,stdin),(rS==rT?EOF:*rS++):*rS++)
#define pc(x) out[plen++]=(x)
#define flush() fwrite(out,1,plen,stdout),plen=0
template<class T=int>inline T read(){
    T x=0;char ch;bool f=1;
    while(!isdigit(ch=gc()))if(ch=='-')f^=1;
    do x=(x<<1)+(x<<3)+(ch^48);while(isdigit(ch=gc()));
    return f?x:-x;
}
template<class T=int>inline void write(T x){
	if(plen>=1000000)flush();
	if(!x)return pc('0'),void();
	if(x<0)pc('-'),x=-x;
	for(;x;x/=10)pstk[++ptop]=x%10;
	while(ptop)pc(pstk[ptop--]+'0');
}
inline void write(const char*s){
	if(plen>=1000000)flush();
	for(int i=0;(*(s+i))!='\000';pc(*(s+(i++))));
}
inline void write(char*const s){
	if(plen>=1000000)flush();
	for(int i=0;(*(s+i))!='\000';pc(*(s+(i++))));
}
bool st;
const int Maxn=2005,N=5e5+5,B=15;
int n,a[2005][2005];
int q;
bitset<2005>t[Maxn<<2],ans[N];
void build(int x,int l,int r,int i){
    if(r-l+1<=B)for(int j=l;j<=r;j++)t[x].set(a[i][j]);
	if(l==r)return;
	int mid=l+r>>1;
	build(x<<1,l,mid,i);build(x<<1|1,mid+1,r,i);
	if(r-l+1>B)t[x]=t[x<<1]|t[x<<1|1];
}
bitset<2005>query(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x];
	int mid=l+r>>1;
	if(mid>=L&&mid<R)return (query(x<<1,l,mid,L,R)|query(x<<1|1,mid+1,r,L,R));
	if(mid>=L)return query(x<<1,l,mid,L,R);
	return query(x<<1|1,mid+1,r,L,R);
}
struct Query{
	int id,l,r,L,R;
};
struct QUery{
	int id,l,r;
};
vector<QUery>G[Maxn];
void solve(int l,int r,vector<Query>Q){
	if(Q.empty())return;
	int mid=l+r>>1;
	for(int i=l;i<=r;i++)G[i].clear();
	vector<Query>sl,sr;
	for(Query it:Q){
		if(it.r<mid)sl.push_back(it);
		else if(it.l>mid)sr.push_back(it);
		else{
			G[it.l].push_back({it.id,it.L,it.R});
			G[it.r].push_back({it.id,it.L,it.R});
		}
	}
	memset(t,0,n*4*sizeof(bitset<2005>));
	for(int i=mid;i>=l;i--){
		build(1,1,n,i);
		for(QUery it:G[i])ans[it.id]|=query(1,1,n,it.l,it.r);
	}
	memset(t,0,n*4*sizeof(bitset<2005>));
	for(int i=mid+1;i<=r;i++){
		build(1,1,n,i);
		for(QUery it:G[i])ans[it.id]|=query(1,1,n,it.l,it.r);
	}
	solve(l,mid,sl);solve(mid+1,r,sr);
}
bool en;
int main(){cerr<<(&st-&en)/1024.0/1024.0<<'\n';
//	freopen("genshin4.in","r",stdin);
//	freopen("genshin.out","w",stdout);
	n=read();
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)a[i][j]=read();
	
	q=read();
	vector<Query>Q;
	for(int i=1;i<=q;i++){
		Q.push_back({i,read(),read(),read(),read()});
	}
	solve(1,n,Q);
	for(int i=1;i<=q;i++)write(ans[i].count()),pc('\n');
	flush();
	return 0;
}


```

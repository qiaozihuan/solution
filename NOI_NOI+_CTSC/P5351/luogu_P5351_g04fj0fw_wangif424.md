## 简述题意

有一颗 $n$ 个点的树，定义 $val(u,v)$ 为从 $u$ 到 $v$ 的简单路径上边权的最大值。给定 $L,R$，求 $2\sum_{dis(u,v)\in[L,R]} val(u,v)$。

## 做法

看到 $dis(u,v)\in[L,R]$，考虑使用淀粉质。记中心为 $h$，过程中统计 $val(h,a)$ 和 $dis(h,a)$，简记为 $v_a，d_a$。

考虑贡献，假定 $dis(i,j)\in[L,R]$，若 $v_i \lt v_j$，则 $v_i$ 不产生贡献，反之有 $v_i$ 的贡献。于是以 $v$ 为关键字升序排序，这样 $v_i$ 会对 $v_j，\forall j \in [1,i-1]$ 都产生贡献。

刚刚忽略了 $dis(i,j)\in[L,R]$ 的限制，现在加上。我们对 $d_i$ 开值域树状数组统计其出现次数，然后有: $dis(i,j)=d_i+d_j\in[L,R] \iff d_j \in [L-d_i,R-d_i]$。树状数组区间求和即可求得 $d_i$ 产生贡献的次数。

最后考虑到我们刚刚将每个子树的信息统一处理，难免产生起点和终点在同一子树的情况。于是对每棵子树分别单独做一次如上过程，再将此贡献减去即可。

## AC 代码：

```cpp
#include <bits/stdc++.h>
#define R(x) x = read()
#define ENDL push('\n');
#define SPACE push(' ');
#define int long long
using namespace std;
char pbuf[1<<20], *pp=pbuf;
inline void push(const char &c) {
	if(pp - pbuf == 1<<20)fwrite(pbuf, 1, 1<<20, stdout),pp = pbuf;
	*pp++ = c;
}
class io {public:~io() {fwrite(pbuf, 1, pp - pbuf, stdout);}} _;
inline void write(int x) {
	if (x<0)x=-x,push('-');
	int sta[35],top=0;
	do {
		sta[top++]=x%10,x/=10;
	} while (x);
	while(top)push(sta[--top]^'0');
}
#ifndef LOCAL
	char buf[1<<23],*p1=buf,*p2=buf;
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#endif
inline int read() {
    int x=0,f=1;char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
    while(isdigit(ch)) x=x*10+(ch^48),ch=getchar();
    return x*f;
}
constexpr int N=3e5+100;
int n,L,R;
struct edge{
	int to,nxt,w;
}v[N<<1];
int fir[N],len;
void add(int x,int y,int w){v[++len]=edge{y,fir[x],w};fir[x]=len;}
int siz[N],miz[N],rt,sum,vis[N];
int val[N],cnt[N];
pair<int,int> hsd[N];int l;
void dfs1(int u,int fa){
	siz[u]=1;
	miz[u]=0;
	for(int i=fir[u];i;i=v[i].nxt){
		if(v[i].to==fa||vis[v[i].to])continue;
		dfs1(v[i].to,u);
		siz[u]+=siz[v[i].to];
		miz[u]=max(miz[u],siz[v[i].to]);
	}
	miz[u]=max(miz[u],sum-siz[u]);
	if(miz[u]<miz[rt])rt=u;
}
void dfs2(int u,int fa){
	hsd[++l]=make_pair(val[u],cnt[u]);
	for(int i=fir[u];i;i=v[i].nxt){
		if(v[i].to==fa||vis[v[i].to])continue;
		val[v[i].to]=max(val[u],v[i].w);
		cnt[v[i].to]=cnt[u]+1;
		dfs2(v[i].to,u);
	}
}
int ans;
int t[N];
int lowbit(int x){return x&-x;}
void add(int pos,int x){
	++pos;
	while(pos<=n+1){
		t[pos]+=x;
		pos+=lowbit(pos);
	}
}
int ask(int pos){
	++pos;
	int r=0;
	while(pos){
		r+=t[pos];
		pos-=lowbit(pos);
	}
	return r;
}
pair<int,int> jud[N];int tot;
void clac(int u){
	tot=0;
	for(int i=fir[u];i;i=v[i].nxt){
		if(vis[v[i].to])continue;
		val[v[i].to]=v[i].w;
		cnt[v[i].to]=1;
		l=0;
		dfs2(v[i].to,u);
		sort(hsd+1,hsd+1+l,less<pair<int,int>>());
		for(int j=1;j<=l;j++){
			if(R>=hsd[j].second)ans-=hsd[j].first*(ask(R-hsd[j].second)-ask(max(0ll,L-hsd[j].second-1)));
			add(hsd[j].second,1);
			jud[++tot]=hsd[j];
		}
		for(int j=1;j<=l;j++){
			add(hsd[j].second,-1);
		}
	}
	sort(jud+1,jud+1+tot,less<pair<int,int>>());
	for(int i=1;i<=tot;i++){
		if(R>=jud[i].second)ans+=jud[i].first*(ask(R-jud[i].second)-ask(max(-1ll,L-jud[i].second-1)));
		add(jud[i].second,1);
	}
	for(int i=1;i<=tot;i++){
		add(jud[i].second,-1);
	}
}
void getans(int u){
	vis[u]=1;
	clac(u);
	for(int i=fir[u];i;i=v[i].nxt){
		if(vis[v[i].to])continue;
		sum=siz[v[i].to];
		rt=0;
		dfs1(v[i].to,u);
		getans(rt);
	}
}
signed main(){
	R(n);R(L);R(R);
	for(int i=1;i<n;i++){
		int R(x),R(y),R(w);
		add(x,y,w);
		add(y,x,w);
	}
	sum=n;
	miz[0]=INT_MAX;
	dfs1(1,0);
	add(0,1);
	getans(rt);
	write(ans*2);
    return 0;
}
```

不可持久化的平衡树，单根号过了。

复合函数，强制在线，考虑分块。

设 $f_{i,j}$ 表示经过第 $i$ 个块后，$j$ 会变成什么。

设块长为 $B$，这样我们就可以在询问的时候做到 $O(q\times(B+\frac{N}{B}))$。

接下来考虑算出 $f$，发现对于一次操作，我们无非就是整体平移、整体取相反数，以及合并。参考[这里](https://www.luogu.com/article/mjzkkixl)，我们这部分的时间复杂度为 $O(n\log^2V)$。

注意在算每个块的时候都要将平衡重置一下。

这部分是 $(\frac{N\times V}{B})$ 的，你考虑每次重置的内容是一样的，可以预处理一个建好的树，每次用就 `copy` 一下，不过应该有更好的建树方法，这里就不探究了，有兴趣的话可以去试一试。

总的话是单根号做法，不过不知道为什么块长要开到 $5000$ 才可过。常数有那么大？？？

附一个[评测记录](https://www.luogu.com.cn/record/195193032)。

```cpp
#include<bits/stdc++.h>
#pragma GCC target("avx")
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
inline int read(char*const s){
	char *t=s,ch;
    while(!isgraph(ch=gc()));
	do(*(t++))=ch;while(isgraph(ch=gc()));
	return (*t)='\000',t-s;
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
const int Maxn=1e5+5,N=1e5;
int n,q,p;
int a[Maxn];
struct tree{
	int ls,rs,si,key,val,mn,mx,tag,tag1;
}t[Maxn],T[Maxn];
inline void fan(int x){
	if(!x)return;
	t[x].tag1^=1;t[x].val=-t[x].val;
	t[x].tag=-t[x].tag;
	swap(t[x].mn,t[x].mx);
	t[x].mn=-t[x].mn;
	t[x].mx=-t[x].mx;
	swap(t[x].ls,t[x].rs);
}
inline void add_(int x,int p){
	if(!x)return;
	t[x].tag+=p;t[x].mn+=p;t[x].val+=p;
	t[x].mx+=p;
}
inline void spread(int x){
	if(t[x].tag1)fan(t[x].ls),fan(t[x].rs),t[x].tag1=0;
	add_(t[x].ls,t[x].tag);add_(t[x].rs,t[x].tag);
	t[x].tag=0;
}
inline void update(int x){
	t[x].mx=max({t[x].val,t[t[x].ls].mx,t[t[x].rs].mx});
	t[x].mn=min({t[x].val,t[t[x].ls].mn,t[t[x].rs].mn});
	t[x].si=t[t[x].ls].si+t[t[x].rs].si+1;
}
void split(int rt,int val,int&x,int&y){
	if(!rt)return x=y=0,void();
	spread(rt);
	if(t[rt].val<=val){
		x=rt;split(t[x].rs,val,t[x].rs,y);
	}else{y=rt;split(t[y].ls,val,x,t[y].ls);}
	update(rt);
}
int merge(int x,int y){
	if(!x||!y)return x^y;
	spread(x);spread(y);
	if(t[x].key<t[y].key){t[x].rs=merge(t[x].rs,y);update(x);return x;}
	t[y].ls=merge(x,t[y].ls);update(y);return y;
}
int cnt,rt;
int rnnd[Maxn];
inline void insert(int val){
	t[++cnt]={0,0,1,rnnd[val],val,val,val,0,0};
	rt=merge(rt,cnt);
}
inline void change(int d){
	int x,y;
	split(rt,d,x,y);
	fan(x);
	add_(x,d);
	add_(y,-d);
	rt=0;
	while(x&&y){
		if(t[x].mn>t[y].mn)swap(x,y);
		int tmp;split(x,t[y].mn,tmp,x);
		rt=merge(rt,tmp);
	}rt=merge(rt,x);
	rt=merge(rt,y);
}
void dfs(int x){
	spread(x);
	if(t[x].ls)dfs(t[x].ls);
	if(t[x].rs)dfs(t[x].rs);
}
int ans[Maxn],wh[Maxn];
const int Base=7000;
int f[Maxn/Base+5][Maxn];
signed main(){
//	freopen("1.in","r",stdin);
	srand(114514);
	for(int i=0;i<=N;i++)rnnd[i]=rand();
	t[0].mn=2e9;
	n=read();q=read();
	for(int i=1;i<=n;i++)a[i]=read();
	int rooot=0;
	for(int j=0;j<=N;j++)insert(j);
	rooot=rt;
	for(int i=1;i<=cnt;i++)T[i]=t[i];
	for(int i=1;i*Base<=n;i++){
		int l=i*Base,r=i*Base+Base-1;
		rt=rooot;
		for(int j=1;j<=cnt;j++)t[j]=T[j];
		for(int j=l;j<=r;j++)change(a[j]);
		dfs(rt);
		for(int j=0;j<=N;j++)f[i][j]=t[j+1].val;
	}
	int last=0;
	while(q--){
		int l=read()^last,r=read()^last,v=read()^last;
		assert((1<=l&&l<=r&&r<=n&&0<=v&&v<=N));
		for(int i=l;i<=r;){
			while(i+Base-1<=r&&i%Base==0){
				v=f[i/Base][v];
				i+=Base;
			}if(i<=r)v=abs(v-a[i]);
			i++;
		}last=v;
		printf("%d\n",v);
	}
	return 0;
}

```

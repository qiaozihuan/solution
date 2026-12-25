有意思的一道题，给我整红温了，记得要开两倍的数组一定要开全啊，不然会像我一样和另一个人一起调，调这个错调两个小时。
## 进入正题
是查找树上一条路径上所有数的质因子的数量并，可以用树上莫队维护每个节点的质因子，发现每个点的不同质因子只有约 $8$ 个，感觉起来可以直接做，但是并不行，数据范围太大了。

只能考虑预处理每个数的一些的质因子，把每个节点所有小于等于 $10000$ 的质因数预处理出来，用树上前缀和维护，在莫队时加上就好。每个节点大于 $10000$ 的质因子最多只有 $2$ 个，这一部分在莫队时暴力加入答案就好了。

其他的就是正常的树上莫队了，如果你这样写 TLE 了，可以加上以下小 tips：

1. 不要用倍增求 LCA，改用树剖或者欧拉序求 LCA 会快很多。
2. 莫队对于块的奇偶性让右端点从左到右或右到左排序。
3. 莫队一个个修改时对于两个质因子不要循环，展开能快 $4s$ 左右。
4. LCA 不要多次求，算完一次可以存一下重复利用。
5. 块长约 $1400$ 最优
6. 经典快读快写。

这样你还 TLE 的话可以私发作者~作者用上面方式冲到最优解了~，有时间可以帮忙看。
```cpp
#include<bits/stdc++.h>
// #define ll long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<22
#define faster 1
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
constexpr int N=300000+10,M=465,inf=0x3f3f3f3f,B=1400;
int n,m,a[N],bl[N*2];
vector<int> G[N];
struct node{
	int l,r,id,x;
	inline bool operator<(const node &_)const{
		if(bl[l]!=bl[_.l]) return l<_.l;
		return (bl[l]&1)?r<_.r:r>_.r;
	} 
}Q[N];
bool vis[N];
int prime[N],cnt,mp[N],tp;
inline void init(){
	vis[1]=1;
	for(int i=2;i<10000;i++){
		if(!vis[i]) prime[++cnt]=i,mp[i]=cnt;
		if(i==M-1)  tp=cnt;
		for(int j=1;j<=cnt&&prime[j]*i<10000;j++){
			vis[prime[j]*i]=1;
			if(i%prime[j]==0) break;
		}
	}
} 
int sum[N][M],num[N][3];
int L[N],R[N],tot,oul[N*2];
int fa[N],dep[N],top[N],sz[N],son[N];
int t[N*2],tt;
inline void dfs1(int x,int f){
	dep[x]=dep[f]+1;
	fa[x]=f; sz[x]=1;
	L[x]=++tot; oul[tot]=x;
	int y=a[x];
	for(int i=1;prime[i]<=y&&i<=tp;i++){
        if(y%prime[i]==0){
            sum[x][i]++;
            while(y%prime[i]==0) y/=prime[i];
        }
	}
	if(y>1){
		if(y<=prime[tp]) sum[x][mp[y]]++;
		else{
			for(int i=tp+1;prime[i]*prime[i]<=y&&i<=cnt;i++){
				if(y%prime[i]==0){
                    num[x][++num[x][0]]=prime[i],t[++tt]=prime[i];
                    while(y%prime[i]==0) y/=prime[i];
                }
			} 
			if(y>1) num[x][++num[x][0]]=y,t[++tt]=y;
		}
	}
	for(int i=1;i<=tp;i++) sum[x][i]+=sum[f][i];
	for(int y:G[x]){
		if(y==f) continue;
		dfs1(y,x);
        sz[x]+=sz[y];
        if(sz[y]>sz[son[x]]) son[x]=y;
	}
	R[x]=++tot; oul[tot]=x;
}
inline void dfs2(int x,int tp){
    top[x]=tp;
    if(son[x]) dfs2(son[x],tp);
    for(int y:G[x]){
        if(y==fa[x]||y==son[x]) continue;
        dfs2(y,y);
    }
}
inline int LCA(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    return dep[x]>dep[y]?y:x;
}
inline int calc(int x,int y,int lca){
	int res=0;
	for(int i=1;i<=tp;i++){
		res+=(sum[x][i]+sum[y][i]-sum[lca][i]-sum[fa[lca]][i])>0;
	}
	return res;
}
int ct[N*2];
int ans[N],res;
int flag[N];
inline void add(int x){
    if(!num[x][0]) return;
    if(num[x][1]){
        if(!flag[x]){
            if(!ct[num[x][1]]) res++;
            ct[num[x][1]]++;
        }else{
            ct[num[x][1]]--;
            if(!ct[num[x][1]]) res--;
        }
    }
	if(num[x][2]){
        if(!flag[x]){
            if(!ct[num[x][2]]) res++;
            ct[num[x][2]]++;
        }else{
            ct[num[x][2]]--;
            if(!ct[num[x][2]]) res--;
        }
    }
	flag[x]^=1;
}
signed main(){
	init(); 
	read(n,m);
	for(int i=1;i<=n*2;i++) bl[i]=(i-1)/B+1;
	for(int i=1;i<=n;i++) read(a[i]);
	for(int i=1,x,y;i<n;i++){
		read(x,y);
		G[x].push_back(y);
		G[y].push_back(x);
	}
	dfs1(1,0); dfs2(1,1);
	sort(t+1,t+1+tt);
	tt=unique(t+1,t+1+tt)-t-1;
	for(int i=1;i<=n;i++){
		if(num[i][1]) num[i][1]=lower_bound(t+1,t+1+tt,num[i][1])-t;
		if(num[i][2]) num[i][2]=lower_bound(t+1,t+1+tt,num[i][2])-t;
	}
	for(int i=1;i<=m;i++){
		read(Q[i].l,Q[i].r),Q[i].id=i;
		if(L[Q[i].l]>L[Q[i].r]) swap(Q[i].l,Q[i].r);
		int lca=LCA(Q[i].l,Q[i].r);
        ans[i]+=calc(Q[i].l,Q[i].r,lca);
		if(lca==Q[i].l) Q[i].l=L[Q[i].l],Q[i].r=L[Q[i].r];
		else Q[i].l=R[Q[i].l],Q[i].r=L[Q[i].r],Q[i].x=lca;
	}
	sort(Q+1,Q+1+m);
	int l=1,r=0;
	for(int i=1;i<=m;i++){
		while(r<Q[i].r) add(oul[++r]);
		while(l>Q[i].l) add(oul[--l]);
		while(r>Q[i].r) add(oul[r--]);
		while(l<Q[i].l) add(oul[l++]);
		if(Q[i].x) add(Q[i].x);
		ans[Q[i].id]+=res;
		if(Q[i].x) add(Q[i].x);
	}
	for(int i=1;i<=m;i++) writeln(ans[i]);
#if faster
	fwrite(pbuf,1,pp-pbuf,stdout);
	pp=pbuf;
#endif
	return 0;
}
/*
3 3
998244353 1000000007 998244353
1 2
1 3
1 2
2 3
1 3

*/
```

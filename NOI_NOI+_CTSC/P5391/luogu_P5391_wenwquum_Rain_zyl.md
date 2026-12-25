## 题目大意

动态维护一个完全背包问题，每次加入一个物品或删除剩下的最后加入的一个物品，并在每次操作后输出答案。

操作次数、值域小于等于 $2\times 10^4$，**时限 5s，内存限制 64MB**。

## 题目大意

这样的时限肯定是要放 $O(nV)$ 的复杂度过啊，那不是大水题吗？维护每个位置的背包数组，每次加入物品即正常背包，否则回溯，复杂度 $O(nV)$。但空间复杂度也是 $O(nV)$，无法接受。

这问题又不能随意滚动，是否就不可做了呢？这时候我们一般都得注意到每次操作只会变化一个物品的量级，可以尝试从这下手。

再思考能够发现，整个操作序列是构成树结构的，那么，我们把操作树建出来，就可以尝试用树论有关的算法来优化。

显然，一个节点的答案是从它到根节点上所有物品的完全背包答案。如果只有一条链，就可以通过滚动将复杂度降到 $O(n)$。而树是有分叉的，一个节点只能有一个儿子不用回溯，其它的节点则必须新建一个 dp 数组。而如果我们使用树链剖分，钦定每个点的那个不用回溯的节点为它的重儿子，则新建数组就相当于跳轻边。而每个节点到根的路径上只有 $O(\log n)$ 条轻边，直接在操作树上 dfs 并维护即可，空间复杂度 $O(V\log n)$，通过此题。

注意：dfs 回溯时要把新建的数组给删了，操作树的根节点应该是空的状态，而不是有一个物品。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =2e4+5,M=5e5+5,inf=(1LL<<31)-1;
const ll llf=1e18,mod=1e9+7,bas=131;
const ui base=13331;
const double eps=1e-9;
using namespace std;
int n,m=read(),v=read(),h[N],to[N],nxt[N],cnt,nw;
inline void add(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;
}
string opt;
int Id[N],siz[N],son[N],a[N],val[N],dp[13][N],f[N],ans[N],tot=1;
inline void dfs(int x){
	siz[x]=1;
	e(x)dfs(y),siz[x]+=siz[y],son[x]=siz[y]>siz[son[x]]?y:son[x];
}
inline void Dfs(int x,int fr){
	rep(i,a[x],v)dp[fr][i]=max(dp[fr][i],dp[fr][i-a[x]]+val[x]),ans[x]=max(ans[x],dp[fr][i]);
	e(x)if(y^son[x]){
		tot++;
		rep(j,1,v)dp[tot][j]=dp[fr][j];
		Dfs(y,tot),tot--;
	}
	if(son[x])Dfs(son[x],fr);
}
int main(){
	rep(i,1,m){
		cin >>opt;
		if(opt=="add"){
			n++;
			a[n]=read(),val[n]=read();
			add(nw,n),f[n]=nw,nw=n;
		}else nw=f[nw];
		Id[i]=nw;
	}
	dfs(0),Dfs(0,1);
	rep(i,1,m)pf(ans[Id[i]]),putchar('\n'); 
    return 0;
}
```

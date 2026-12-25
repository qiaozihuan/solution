### 简要题意
假设有两颗树 $D$，$T$，对于 $D$ 的每个子树，每次将其挂在 $T$ 的任意节点下，最终得到了一颗新树 $T'$。  

现在给定 $T'$ 形态和 $T$ 的大小，求所有合法的不同形态的 $D$ 的大小。  

### 思路
涉及树的形态的问题可以考虑树哈希。  

先对原树进行树哈希，然后统计每种哈希值对应的子树个数。  

接下来去枚举节点 $x$ 是否是 $D$ 挂上来的根节点。  

如果是，必须满足其子树内所有点的子树大小和恰等于 $n-m$，并且这样的节点的子树和是 $O(n)$ 的，因为越靠近根节点子树大小单调递增，所以一条链上至多出现一个合法点，所以所有合法点的子树必然不交。  

然后暴力检查点 $x$ 的所有子树 $y$ 的结构是否在原树中的出现次数大于等于 $dep_y$，其中 $dep_y$ 是 $y$ 到 $x$ 的距离，因为点 $y$ 到 $x$ 上的点在原树中至少取了一个对应的结构了，然后在这些结构中，$y$ 都出现了但是不能取，所以出现次数必须严格大于以上的点。  

### 代码：
```cpp
#include <cstdio>
#include <cstdlib>
#include <queue>
#include <algorithm>
#include <cstring>
#include <iostream>
#include <vector>
#include <unordered_map>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define GO(x) for(int i = h[x],y = e[i];i;y = e[i=ne[i]])
#define pb push_back
#define mp std::unordered_map
static char stkk[200];
typedef unsigned long long ull;
typedef long long ll;
inline void output(int x){
	if(!x)return putchar('0'),void();
	if(x<0)x = ~x+1,putchar('-');
	int top = 0;
	for(;x;stkk[++top]=x%10^48,x/=10);
	for(;top;putchar(stkk[top--]));
}
inline void readx(int &x){
	x = 0;int y = 1;char c = getchar();
	for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
	for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
	x *= y;
}
const int N = 5e5+10,mask = 114514;
static int e[N<<1],ne[N<<1],h[N],tot,n,m,g[N],stk[N],fa[N],top;
inline void add(int x,int y){e[++tot] = y,ne[tot] = h[x],h[x] = tot;}
static ull hsh[N];
static ll f[N];
static mp<ull,int> ct;
static mp<ull,bool> vis;
inline ull get(ull x){
	x^=mask;
	x^=x<<13;
	x^=x>>17;
	x^=x<<5;
	x^=mask;
	return x;
}
void dfs1(int x,int fr){
	hsh[x] = 45,g[x] = 1,fa[x] = fr;
	GO(x)if(y^fr)dfs1(y,x),hsh[x]+=get(hsh[y]),g[x]+=g[y],f[x]+=f[y];
	f[x]+=g[x];
	if(f[x]==n-m)stk[++top] = x;
	++ct[hsh[x]];
}
bool dfs2(int x,int fr,int dep){
	if(ct[hsh[x]]<dep)return 0;
	GO(x)if(y^fr)if(!dfs2(y,x,dep+1))return 0;
	return 1;
}
signed main(){
	readx(n),readx(m);
	int tx,ty;FOR(i,2,n)readx(tx),readx(ty),add(tx,ty),add(ty,tx);
	dfs1(1,0);
	int ans = 0;
	FOR(i,1,top)if(!vis[hsh[stk[i]]]){
		vis[hsh[stk[i]]] = 1;
		ans+=dfs2(stk[i],fa[stk[i]],1);
	}	output(ans),putchar(10);
	return 0;
}
````

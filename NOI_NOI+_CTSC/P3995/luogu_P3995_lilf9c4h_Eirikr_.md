## 思路

我们考虑为什么重链剖分会有多种剖分情况——因为可能有多个重儿子存在。而我们可以选择任意一个作为真正的重儿子。重儿子指的是其子树大小大于等于其它儿子的子树大小。

这里对题意的理解有误。题意是我们可以所以分配重儿子和轻儿子而不需要受到子树大小的干扰。

那么我们来考虑本题的做法。先找到策略。我们模拟每一个询问 $(u,v)$，把每个被经过的点的 $cnt$ 都加上 $1$。最后我们考虑每一个有儿子的节点——我们选择 $cnt$ 最大的那个儿子作为其重儿子。

为什么？我们考虑到树链剖分中访问链的条数其实就等于我们跳到链头跳了几次。那么我们肯定让跳的次数越少越好。这里我们证明一下为什么选择 $cnt$ 最大的儿子是最优的。

---

我们考虑一个节点 $x$，其儿子为 $v\in \text{son(x)}$，那么设 $v'$ 为其中 $cnt$ 最大的那个 $v$，其余的 $v$ 我们称为 $v_i$。我们也令重儿子为 $z$，虽然现在还不知道 $z$ 具体的编号。那么我们知道对于 $z$，我们可以从 $x$ 上连一条重边（或者是把 $x$ 的重边延续下来）而不需要另起一条边。但是其它的儿子就需要。

于是从其它儿子 $v_i$ 中过来的询问（说人话就是对于询问 $u→v$，其路径经过了点 $v_i$）就需要先跳到 $v_i$ 后再走到 $x$ 并且往上跳（注意这里跳到 $x$ 后会立马往上跳到 $x$ 的链顶，因此从 $v_i$ 跳到 $x$ 并不属于跳到链头的范畴，即不被统计）。而如果是从 $z$ 过来的询问，这直接越过了 $z$ 和 $x$ 到了 $x$ 的链头（当然也是 $z$ 的链头，或者说是 $z$ 所在的链的链头）。

因此我们发现，对于一个 $x$，其所有儿子中只有重儿子那里不会发生一次跳链。那么从 $v$ 处发生一次跳链跳到 $x$ 所在的链头，会提供多少代价呢？那就是 $cnt_v$（换一种说法就是有 $cnt_v$ 个询问会在此处需要跳链）。因此，既然我们要让代价最小，那么就要让 $x$ 的所有儿子中唯一一个不需要跳链的点是 $cnt$ 最大的那个点。因此我们把 $cnt$ 最大的那个点作为 $x$ 的重儿子即可。

---

最后我们考虑如何处理出 $cnt$ 数组。这时一个很常用的技巧——**树上差分**。假设我们要把 $u-v$ 路径上的每一个点都 $+1$，那么我们可以把 $q_u+1,q_v+1$，然后在 $\text{lca(u,v)}$ 的祖先处 $-1$ 即可。最后一遍 dfs 来用差分数组 $q$ 还原 $cnt$ 数组即可。

然后按上面规定重儿子的方法跑 dfs 得出每一个非叶子节点的重儿子即可。

---

```C++
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define ps second
#define pf first
 
 
#define rd read()
int read(){
	int xx=0,ff=1;
	char c=getchar();
	while(c<'0'||c>'9') {if(c=='-') ff=-1;c=getchar();}
	while(c>='0'&&c<='9') xx=xx*10+(c-'0'),c=getchar();
	return xx*ff;
}
void write(int out){
	if(out<0) putchar('-'),out=-out;
	if(out>9) write(out/10);
	putchar(out%10+'0');
}
 
 
const int M=2e6+5;
const int N=3e5+5;
const int INF=1e9+5;
const int MOD2=1e9+7;

int n, m, tot;
int h[N];
struct Edge{
   int to, nxt;
}e[N];


int cnt[N], dep[N], z[N];
int fa[N][22];

void add(int u, int v){
   e[++tot].to = v;e[tot].nxt = h[u];
   h[u] = tot;
}

void dfs1(int u, int d = 1){
   dep[u] = d;
   for (int i = h[u]; i; i = e[i].nxt){
       int v = e[i].to;
       if (dep[v])continue;
       fa[v][0] = u;
       dfs1(v, d + 1);
   }
}

void dfs2(int u){
   for (int i = h[u]; i; i = e[i].nxt){
       int v = e[i].to;
       if (v == fa[u][0])continue;
       dfs2(v);
       cnt[u] += cnt[v];
       if (cnt[v] >= cnt[z[u]])z[u] = v;
   }
}

int lca(int u, int v){
   if (dep[u] > dep[v])
       swap(u, v);
   for (int i = 20; i >= 0; --i)
       if (dep[fa[v][i]] >= dep[u])v = fa[v][i];
   if (u == v)return u;
   for (int i = 20; i >= 0; --i)
       if (fa[u][i] != fa[v][i]){
           u = fa[u][i];
           v = fa[v][i];
       }
   return fa[u][0];
}
signed main(){
   n=rd,m=rd;
   for (int i = 1; i < n; ++i){
	int a=rd,b=rd;
       add(a, b);
       add(b, a);
   }
   dfs1(1);
   for (int j = 1; j <= 20; ++j)
       for (int i = 1; i <= n; ++i)
           fa[i][j] = fa[fa[i][j - 1]][j - 1];

   for (int i = 1; i <= m; ++i){
	int a=rd,b=rd;
       int anc = lca(a, b);
       if (fa[a][0] != anc){
           cnt[a]++;
           cnt[anc]--;
       }
       if (fa[b][0] != anc){
           cnt[b]++;
           cnt[anc]--;
       }
   }
   dfs2(1);
   for (int i = 1; i <= n; ++i)
       cout << z[i] << endl;
   return 0;
}
```

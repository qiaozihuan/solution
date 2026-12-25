首先我们要求的是最小而不是最大。然后我们发现一个惊人的事实：分母是以 $1$ 递增的，而分子却是成倍递增的。

然后我们证明一个性质：不能选择 $p_i$ 大于 $2$ 的点，否则肯定更劣。证明如下：

最优情况下是这样一个情况，一个 $3$ 旁边有两串 $1$。

当两串 $1$ 长度分别为 $x,y$ 时，单挑一串的最小代价为 $\dfrac{1}{\min\{x,y\}}$，如果连起来则为 $\dfrac{3}{x+y+1}$。

我们知道，$2\min\{x,y\}\geq x+y$，所以 $\dfrac{2}{2\min\{x,y\}}\leq \dfrac{2}{x+y}$。

由于 $x+y>0$，所以 $\dfrac{3}{x+y+1}>\dfrac{2}{x+y}$，于是 $\dfrac{1}{\min\{x,y\}}<\dfrac{3}{x+y+1}$。

再证一个性质：选一个 $2$ 可能更优。

当两串 $1$ 长度分别为 $x,y$ 时，单挑一串的最小代价为 $\dfrac{1}{\min\{x,y\}}$，如果连起来则为 $\dfrac{2}{x+y+1}$。

此时，$\dfrac{2}{x+y+1}<\dfrac{2}{x+y}$，而 $\dfrac{2}{2\min\{x,y\}}\leq \dfrac{2}{x+y}$。$\dfrac{2}{2\min\{x,y\}}$ 与 $\dfrac{2}{x+y}$ 当且仅当 $x=y$ 时相等。也就是说，$2$ 左右两边有相等长度的 $1$，比单选那一段更优。

再证一个性质：最多只能选一个 $2$。

这个证明就比较容易了，通过上面的结论，我们知道当且仅当 $2$ 左右连续的一段 $1$ 长度相同才更优，如果中间有一个 $2$，那么必然不满足上述结论，所以得证。

---

性质推得差不多了，那么下面我们就考虑怎么求它。

考虑 dp。以 $1$ 为根。令 $f_{u,0}$ 表示向上选择了连续的一段 $1$（向上指选择的一段 $1$ 必然连续且深度严格递减）。$f_{u,1}$ 表示向上选择了连续的一段 $1$ 后（长度可为 $0$），又选了一个 $2$ 后，再向上选了连续的一段 $1$。

如果当前点权值为 $1$，那么显然可以对两个的 $f$ 数组进行更新。

对于只选 $1$ 的情况，这个节点可以从它的子节点选一个最小的只选一的 $f$ 向上转移，也就是 $f_{u,0}=\min\{f_{v_0}\}$ 后再加上转移的东西。

对于中间夹一个 $2$ 的情况，显然也是从子节点选个最小的向上转移，因为当前节点无法重新再次向上。

然后如果当前点权值为 $2$，那么对于连续的一段 $1$ 显然无法转移，因为有个 $2$ 挡着。所以直接赋值为 $0$。对于夹个 $2$ 的情况，无法从子节点已有的夹着 $2$ 向上转移，只能从连续的一段 $1$，再根据这个 $2$ 转移。也就是 $f_{u,1}=\min\{f_{v,0}\}$ 后再加要转移的东西。

当我们把这个 dp 数组预处理好后，我们发现有以下几种情况：

- 选取连续的一段 $1$，当前节点值为 $1$（最后选取的是连续的一段 $1$）。那么直接对自己的子树中选出连续的一段 $1$ 的最小和次小（不在同一子树）相加即可。

- 选取连续的一段 $1$，当前节点值为 $2$（最后选取的是夹着 $2$ 的连续一段 $1$）。这个情况的转移和上面同理，因为不可能从中间夹的转移过来，否则就有多个 $2$ 了。

- 选取夹着 $2$ 的一段，当前节点值为 $1$（最后选取的是夹着 $2$ 的连续一段 $1$）。那么求出夹着 $2$ 和连续一段 $1$ 的最小和次小。如果两个最小不在同一子树，就直接选这两个，否则就选择一个次小加一个最小的最小值。

- 选取夹着 $2$ 的一段，当前节点值为 $2$。这显然不合法。因为必然存在多个 $2$。

这样处理完就好了。复杂度为 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e6+5;
int n,TT,F[maxn],T[maxn],N[maxn],p[maxn];
int to[maxn],nxt[maxn],fir[maxn],tot,fl,o=1e9;
bool vis1[maxn],vis2[maxn];
struct edge{
	int x,y;
	void C(){x=1,y=1e9;}
	bool friend operator >= (edge x,edge y){
		if(x.x==0&&x.y==0)return 0;
		double z=x.x*1.0/x.y,z2=y.x*1.0/y.y;
		return z<=z2;}
	edge friend operator + (edge x,edge y){
		edge z;
		z.x=x.x+y.x;
		z.y=max(x.y,y.y);
		return z;}}f[maxn][2],ans;
void add1(int x,int y){
	T[++TT]=y;
	N[TT]=F[x];
	F[x]=TT;}
void add2(int x,int y){
	to[++tot]=y;
	nxt[tot]=fir[x];
	fir[x]=tot;}
void mn(edge &x,edge y){x=(x>=y?y:x);}
void down(edge &x){
	if(!x.x||!x.y)return ;
	int k=__gcd(x.x,x.y);
	x.x/=k,x.y/=k;}
void dfs1(int u,int fa){
	vis1[u]=1;
	for(int i=F[u];i;i=N[i]){
		int v=T[i];
		if(v==fa||p[v]>2)continue;
		add2(v,u),add2(u,v);
		dfs1(v,u);}}
void dfs2(int u,int fa){
	vis2[u]=1;
	edge min0,min1,cmin0,cmin1,z;
	int son0=0,son1=0,cson0=0,cson1=0;
	min0.C(),min1.C(),cmin0.C(),cmin1.C();
	for(int i=fir[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa)continue;
		dfs2(v,u);
		if(min0>=f[v][0]){	
			cmin0=min0,cson0=son0;
			min0=f[v][0],son0=v;}
		else if(cmin0>=f[v][0])
			cmin0=f[v][0],cson0=v;
		if(min1>=f[v][1]){
			cmin1=min1,cson1=son1;
			min1=f[v][1],son1=v;}
		else if(cmin1>=f[v][1])
			cmin1=f[v][1],cson1=v;}
	if(p[u]==1){
		z=(edge){1,1};
		if(min0.x==1&&min0.y==1e9)f[u][0]=z;
		else f[u][0]=min0+z;
		if(min1.x==1&&min1.y==1e9)f[u][1].C();
		else f[u][1]=min1+z;
		if(son0&&son1){
			if(son0!=son1)mn(ans,min0+min1+z);
			if(son0!=cson1&&son1!=cson0)mn(ans,min0+cmin1+z),mn(ans,cmin0+min1+z);}}
	else{
		z=(edge){1,2};
		f[u][0]=(edge){0,0};
		if(min0.x==1&&min0.y==1e9)f[u][1]=z;
		else f[u][1]=min0+z;}
	mn(ans,min0+cmin0+z);
	if(f[u][0].x&&f[u][0].y)mn(ans,f[u][0]);
	mn(ans,f[u][1]);}
signed main(){
	ans.C();
	scanf("%d",&n);
	for(int x,y,i=1;i<n;i++)
		scanf("%d%d",&x,&y),
		add1(x,y),add1(y,x);
	for(int i=1;i<=n;i++)
		scanf("%d",&p[i]),o=min(o,p[i]);
	for(int i=1;i<=n;i++)
		if(p[i]<=2&&!vis1[i])dfs1(i,0);
	for(int i=1;i<=n;i++)
		if(vis1[i])fl=1;
	if(!fl){
		printf("%d/1\n",o);
		return 0;}
	for(int i=1;i<=n;i++)
		if(!vis2[i]&&vis1[i])dfs2(i,0);
	down(ans);
	printf("%d/%d\n",ans.y,ans.x);
	return 0;}
```

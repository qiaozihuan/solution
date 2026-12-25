### [P14322 「ALFR Round 11」E 空崎ヒナ](https://www.luogu.com.cn/problem/P14322)

**标签：扫描线，单调栈**

### Solution

全世界只有我被卡常/ll

首先这个 $x$ 肯定是没用的，把每个 $b_i$ 变为 $|b_i-x|$，原问题就会转化为求 $\sum[a_i|b_y]$。

先考虑拆 $\max$，用单调栈求出每个 $a_i$ 作为 $\max$ 的极长区间 $[l_i,r_i]$，注意有相同数字，要左开右闭。

然后考虑每个 $a_i$ 的贡献，记询问区间为 $[L,R]$，对于 $l_i\le L\le i\le R$ 的询问会累加 $\sum\limits_{j=i}^{\min(R,r_i)}[a_i|b_j]$ 的贡献。

然后拆这个 $\min(R,r_i)$，容易发现当 $a_i$ 是 $[L,R]$ 中最靠右的最大值时 $\min(R,r_i)=R$，其他时候都有 $\min(R,r_i)=r_i$。

所以我们先用线段树可以求出每个询问 $\min(R,r_i)=R$ 的 $i$，不妨记为 $x$。令 $v_i=\sum\limits_{j=i}^{r_i}[a_i|b_j]$，一次询问的答案就是 $\sum\limits_{i=1}^n[l_i\le L\le i\le R]v_i-\sum\limits_{j=R+1}^{r_x}[a_x|b_j]$。

考虑怎么算这坨式子，先来看 $v_i$ 的预处理，很明显能差分成 $\sum\limits_{j=1}^{r_i}[a_i|b_j]-\sum\limits_{j=1}^{i-1}[a_i|b_j]$。

这个直接对 $j$ 扫描线扫过去就行，开个桶 $t$ 每次将所有 $b_j$ 的因数加一，查询 $i$ 时对应的值就是 $t_{a_i}$。然后因数枚举肯定不能每次 $O(\sqrt V)$，所以可以考虑一开始预处理 $1$ 到 $V$ 内所有因数，这样时间复杂度是调和级数 $O(V\log V)$，但空间比较吃紧。也可以考虑直接欧拉筛出每个数最小因子，然后 dfs 搜出所有因数。

处理出 $v_i$ 后，$\sum\limits_{i=1}^n[l_i\le L\le i\le R]v_i$ 就是个二维数点模板了，BIT 扫描线就行。

至于 $\sum\limits_{j=R+1}^{r_x}[a_x|b_j]$ 的处理，一样差分成 $\sum\limits_{j=1}^{r_x}[a_x|b_j]-\sum\limits_{j=1}^{R}[a_x|b_j]$ 挂扫描线上做，每次直接将贡献累加到对应询问里就行。

最后还要注意处理 $b_i=0$ 的情况（此处指转化后的 $b_i$），此时一定对询问有贡献，直接前缀和就行。

时间复杂度 $O(n\log n+n\tau(V))$。

### Code

代码是卡常前的，可读性会好一点。

```cpp
#include<bits/stdc++.h>
#define INF 1e18
#define N 1000005
#define lb(x) (x&(-x))
using namespace std;
struct star{
	int id,op,idx;
};
struct tree{
	int v,id;
}t[N<<2];
struct node{
	int l,r;
}e[N];
const int mx=1e6,M=21;
int n,m,qwq,a[N],b[N],l[N],r[N],L[N],R[N],cnt[N];
int stk[N],fnt,ans[N],tot[N],val[N],vis[N],s[N];
vector<int>ys[N];
vector<star>vt[N],vv[N];
struct BIT{
	int t[N];
	void add(int x,int y){
		for(int i=x;i<=n;i+=lb(i)) t[i]+=y;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lb(i)) res+=t[i];
		return res;
	}
}T;
void push_up(int p){
	if(t[p<<1].v>t[p<<1|1].v) t[p].v=t[p<<1].v,t[p].id=t[p<<1].id;
	else t[p].v=t[p<<1|1].v,t[p].id=t[p<<1|1].id;
}
void build(int p,int l,int r){
	if(l==r){t[p].id=l,t[p].v=a[l];return;}
	int mid=l+r>>1;
	build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	push_up(p);
}
tree query(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R) return t[p];
	int mid=l+r>>1; tree lt,rt;
	if(L<=mid) lt=query(p<<1,l,mid,L,R);
	if(R>mid) rt=query(p<<1|1,mid+1,r,L,R);
	if(R<=mid) return lt; if(L>mid) return rt;
	if(lt.v>rt.v) return lt; return rt;
}
void init(){
	for(int i=1;i<=n;i++){
		while(fnt&&a[stk[fnt]]<a[i]) r[stk[fnt--]]=i-1;
		stk[++fnt]=i;
	}
	while(fnt) r[stk[fnt--]]=n;
	for(int i=n;i;i--){
		while(fnt&&a[stk[fnt]]<=a[i]) l[stk[fnt--]]=i+1;
		stk[++fnt]=i;
	}
	while(fnt) l[stk[fnt--]]=1;
	for(int i=1;i<=mx;i++)
		for(int j=i;j<=mx;j+=i) cnt[j]++;
	for(int i=1;i<=mx;i++) if(vis[i]) ys[i].reserve(cnt[i]);
	for(int i=1;i<=mx;i++)
		for(int j=i;j<=mx;j+=i) if(vis[j]) ys[j].push_back(i);
	build(1,1,n);
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m>>qwq;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++){
		cin>>b[i],b[i]=abs(b[i]-qwq),vis[b[i]]=1;
		s[i]=s[i-1]+(!b[i]);
	}
	for(int i=1;i<=m;i++) cin>>e[i].l;
	for(int i=1;i<=m;i++) cin>>e[i].r; init();
	for(int i=1,pos;i<=m;i++){
		pos=query(1,1,n,e[i].l,e[i].r).id;
		vv[r[pos]].push_back(star{pos,-1,i});
		vv[e[i].r].push_back(star{pos,1,i});
	}
	for(int i=1;i<=n;i++){
		vt[r[i]].push_back(star{i,1,0});
		vt[i-1].push_back(star{i,-1,0});
	}
	for(int i=1;i<=n;i++){
		for(int v:ys[b[i]]) tot[v]++;
		for(star t:vv[i]) ans[t.idx]+=t.op*tot[a[t.id]];
		for(star t:vt[i]) val[t.id]+=t.op*tot[a[t.id]];
		vv[i].clear(),vv[i].shrink_to_fit();
		vt[i].clear(),vt[i].shrink_to_fit();
	}
	for(int i=1;i<=n;i++) vt[l[i]].push_back(star{i,0,0});
	for(int i=1,pos;i<=m;i++) vv[e[i].l].push_back(star{i,0,0});
	for(int i=1;i<=n;i++){
		for(star t:vt[i]) T.add(t.id,val[t.id]);
		for(star t:vv[i]) ans[t.id]+=T.query(e[t.id].r)-T.query(i-1);
		vt[i].clear(),vt[i].shrink_to_fit();
		vv[i].clear(),vv[i].shrink_to_fit();
	}
	for(int i=1;i<=m;i++) cout<<ans[i]+s[e[i].r]-s[e[i].l-1]<<" ";
	return 0;
}
```

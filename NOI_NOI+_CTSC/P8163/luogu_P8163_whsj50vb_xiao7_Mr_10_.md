好的如你所见，这道题给了几条**有方向**的线路，然后 $q$ 组询问，每次要求我们必须乘坐最少的不同的线路从 $S$ 到达 $T$，问答案是什么，没有输出 $-1$。

考虑对线路进行分类，大致可以分为从起点至 $n$ 方向的线路和从起点至 $1$ 方向的线路。其中，为了叙述方便，我们称至 $n$ 方向的线路为**正方向线路**，反之称其为**反方向线路**。

然后对于每一个询问 $(st,ed)$，表示从 $st$ 至 $ed$。

当 $st$ 小于 $ed$ 时，说明我们可以只通过走正方向线路来跑到终点，因为如果我换乘了某一个反方向线路后能够到达，还不如不换直接到达，可以证明对于这种情况我们只需要考虑正方向线路。

当 $st$ 大于 $ed$ 时同理，我们只需要考虑反方向线路。

故对于每一询问判断一下其方向然后尝试以最快的速度跳跃即可，具体的可以先对正方向线路按左端点为第一关键字右端点为第二关键字进行排序从小到大，反方向就是右端点第一，左端点第二，从大到小排序，然后通过暴力查找的方法做到每次询问 $O(m)$ 的方式解决。

总的时间复杂度为 $O(qm)$，不足以通过本题。

每次只跳跃一个区间有些浪费，因为答案是 $m$ 量级的，所以没有更好的方法能够加速一个一个跳跃区间的过程了，既然跳跃一次不行，就考虑一次跳跃多个。

利用**倍增**的思想可以很好的解决这个问题，具体的，类似求最近公共祖先的问题，令 $l(i,j)$ 为从 $i$ 开始沿着 $2^j$ 个反方向路径能够跳跃的最远位置，令 $r(i,j)$ 为从 $i$ 开始沿着 $2^j$ 个正方向路径能够跳跃的最远位置。

其中，如果我们从 $st$ 跳跃了 $2^i$ 个区间那么我们就可以到达 $l(st,i)$ 至 $r(st,i)$ 中的**任意**一个点。因为如果我能够跳到某个点，就说明必然有走法能够从 $i$ 到达该点，而且路径是连续的，所以 $i$ 至该点的所有点都能够到达。

故考虑一直跳跃区间，但是必须满足跳跃后目前能够任意跳跃到的区间 $(l,r)$ 不能够完全包括询问区间 $(st,ed)$。这是显然的，然后最后跳跃一次即可。注意特别判断能否跳跃到，如果在最后跳跃一次后跳跃不到就说明没有可行解。

考虑倍增数组怎么求，可以这样想，假设我们求出了 $l(i,j-1)$ 和 $r(i,j-1)$。那么是不是我们能够到达的点就在 $(i,j-1)$ 与 $r(i,j-1)$ 之间，其他的目前到不了，那我们可以通过在其中的一个点**作为跳板**到达某一个点，故其递推公式为：

$l(i,j)=\min(l(i,j),l(id,j−1))$。

$r(i,j)=\max(r(i,j),r(id,j−1))$。

其中 $id \in [l(i,j-1),r(i,j-1)]$。但是显然这样时间复杂度过不去，挂个数据结构维护即可，建议使用线段树。

但是有个问题，就是如何求 $l(i,0)$ 与 $r(i,0)$，~~这个你总不能从负数转移过来吧~~。我们可以考虑运用单调队列的方式分别求解。

对于反方向的线路 $(l,r)$，都满足 $l > r$，把它看做一个区间。故以 $l$ 为第一关键字，以 $r$ 为第二关键字从大到小排序，然后倒序求解 $l(i,0)$。排序后，相当于我们把 $l$ 对其的影响消掉，然后考虑 $r$ 的问题。根据其性质，如果一个区间的 $l$ 大于了另一个区间的 $l$，且另一个区间也包括了位置 $i$，那么当前区间就没有必要存在了，因为它一定不会更新答案，直接弹出队列即可。对了，加入区间的时候记得利用指针**把合法的区间都加入其中**，因为它一次性可能不止加入一个，而每次加入一个都需要**弹出**队列尾部不优秀的答案。然后也要把非法答案弹出，如果目前位置 $i$ 加上题目给定的值 $k$ 的位置没有被区间所包含就直接弹出。

对于正方向的线路同理，以 $l$ 为第一关键字，以 $r$ 为第二关键字从小排序，然后正序求解即可。

时间复杂度为 $O(n \log n^2)$。

```cpp
void init(){
	for(int i = 1;i <= n;i++)f[i][0]=g[i][0]=i;
	sort(up+1,up+1+upl);
	sort(down+1,down+1+downl,greater<pair<int,int> >());
	head=1,tail=0;
	for(int i = 1,r = 1;i <= n;i++){
		while(r<=upl&&up[r].fi<=i){
			int tmpr=up[r].se;
			while(head<=tail&&up[q[tail]].se<=tmpr)tail--;
			q[++tail]=r;
			r++;
		}
		while(head<=tail&&up[q[head]].fi<=i-k)head++;
		if(head<=tail)f[i][0]=max(f[i][0],up[q[head]].se);
	}
	head=1,tail=0;
	for(int i = n,r = 1;i >= 1;i--){
		while(r<=downl&&down[r].fi>=i){
			int tmpl=down[r].se;
			while(head<=tail&&down[q[tail]].se>=tmpl)tail--;
			q[++tail]=r;
			r++;
		}
		while(head<=tail&&down[q[head]].fi>=i+k)head++;
		if(head<=tail)g[i][0]=min(g[i][0],down[q[head]].se);
	}

}
```

然后利用线段树加速求解。

```cpp
	rt[0].build(1,1,n,0);
	for(int j = 1;j <= 16;j++){
		for(int i = 1;i <= n;i++){
			tree tmp=rt[j-1].query(1,1,n,g[i][j-1],f[i][j-1]);
			f[i][j]=tmp.maxr,g[i][j]=tmp.minl;
		}
		rt[j].build(1,1,n,j);
	}
```

最后，倍增的求取答案。

```cpp
int getans(int st,int ed){
	int l = st,r = st,ans=0;
	for(int i = 16;i >= 0;i--){
		tree tmp=rt[i].query(1,1,n,l,r);
		if(tmp.minl<=ed&&ed<=tmp.maxr)continue;
		l=tmp.minl,r=tmp.maxr,ans+=(1<<i);
	}
	tree tmp=rt[0].query(1,1,n,l,r);
	if(tmp.minl<=ed&&ed<=tmp.maxr)return ans+1;
	return -1; 
}
```

总体的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fi first 
#define se second
const int N=1e5+5,M=2e5+5;
pair <int,int> up[M],down[M];
int n,k,m,l,r,upl,downl,f[N][17],g[N][17],head,tail,q[M];
struct tree{
	int minl,maxr;
};
tree merge(tree x,tree y){
	tree ans;
	ans.minl=min(x.minl,y.minl);
	ans.maxr=max(x.maxr,y.maxr);
	return ans;
}
struct Point{
	tree c[N<<2];
	void updata(int x){	
		c[x]=merge(c[x<<1],c[x<<1|1]);
	}
	void build(int x,int l,int r,int dep){
		if(l==r){
			c[x].minl=g[l][dep],c[x].maxr=f[l][dep];
			return;
		}
		int mid=(l+r)>>1;
		build(x<<1,l,mid,dep);
		build(x<<1|1,mid+1,r,dep);
		updata(x);
	}
	tree query(int x,int l,int r,int s,int t){
		if(l>=s&&r<=t)return c[x];
		int mid=(l+r)>>1;
		if(s>mid)return query(x<<1|1,mid+1,r,s,t);
		else{
			if(t<=mid)return query(x<<1,l,mid,s,t);
			return merge(query(x<<1,l,mid,s,t),query(x<<1|1,mid+1,r,s,t));
		}
	}
}rt[17];
void init(){
	for(int i = 1;i <= n;i++)f[i][0]=g[i][0]=i;
	sort(up+1,up+1+upl);
	sort(down+1,down+1+downl,greater<pair<int,int> >());
	head=1,tail=0;
	for(int i = 1,r = 1;i <= n;i++){
		while(r<=upl&&up[r].fi<=i){
			int tmpr=up[r].se;
			while(head<=tail&&up[q[tail]].se<=tmpr)tail--;
			q[++tail]=r;
			r++;
		}
		while(head<=tail&&up[q[head]].fi<=i-k)head++;
		if(head<=tail)f[i][0]=max(f[i][0],up[q[head]].se);
	}
	head=1,tail=0;
	for(int i = n,r = 1;i >= 1;i--){
		while(r<=downl&&down[r].fi>=i){
			int tmpl=down[r].se;
			while(head<=tail&&down[q[tail]].se>=tmpl)tail--;
			q[++tail]=r;
			r++;
		}
		while(head<=tail&&down[q[head]].fi>=i+k)head++;
		if(head<=tail)g[i][0]=min(g[i][0],down[q[head]].se);
	}
	rt[0].build(1,1,n,0);
	for(int j = 1;j <= 16;j++){
		for(int i = 1;i <= n;i++){
			tree tmp=rt[j-1].query(1,1,n,g[i][j-1],f[i][j-1]);
			f[i][j]=tmp.maxr,g[i][j]=tmp.minl;
		}
		rt[j].build(1,1,n,j);
	}
}
int getans(int st,int ed){
	int l = st,r = st,ans=0;
	for(int i = 16;i >= 0;i--){
		tree tmp=rt[i].query(1,1,n,l,r);
		if(tmp.minl<=ed&&ed<=tmp.maxr)continue;
		l=tmp.minl,r=tmp.maxr,ans+=(1<<i);
	}
	tree tmp=rt[0].query(1,1,n,l,r);
	if(tmp.minl<=ed&&ed<=tmp.maxr)return ans+1;
	return -1; 
}
int qt;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k >> m;
	for(int i = 1;i <= m;i++){
		cin >> l >> r;
		if(l<r)up[++upl]=make_pair(l,r);
		else down[++downl]=make_pair(l,r);
	}
	init();   
 /*for(int i = 0;i <= 2;i++){
    	for(int j = 1;j <= n;j++)cout << "{" << g[j][i] << "," << f[j][i] << "}  ";
    	cout << "\n";
	}*/
	cin >> qt;
	for(int i = 1;i <= qt;i++){
		cin >> l >> r;
		cout << getans(l,r) << "\n";
	}
	return 0;
}

```

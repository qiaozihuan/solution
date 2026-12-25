两个多月之前做的了，题挺好的，写一下。

现在我们要在树上支持三个操作。加特殊点，抹除特殊点，求特殊点路径覆盖边的长度。这种东西看起来挺难搞的，那我们就一步一步模拟着来看。

人类直觉做法，发现所有情况可以分类讨论，假定当前点为 $u$，我们肯定是要找他前后**最优**的点来计算路径，这里是可以直接二分的，可能会发现有情况满足取的不会是最近的点，但是这种是不影响结果的，放到了下面去讲。

只有前驱或者只有后继的情况没什么好讨论的，我们考虑一般情况。

拟定当前的根有三棵子树，每棵子树下挂着一堆点，令 $u$ 在中间子树的某个节点上，他下面也有子节点。

![丑图](https://cdn.luogu.com.cn/upload/image_hosting/5apfkoy9.png)

画出图类似这样，我们记根的三棵子树分别为 $x$，$y$，$z$，特别地，我们令 $y$ 子树内 $x$ 往上到根的部分记作 $v$，往下的部分记作 $w$。

此处以增加为例，删除同理，讨论三个点的位置关系，前驱为 $pre$，后继为 $nxt$：

- $pre$ 在 $x$ 子树内，$nxt$ 在 $w$ 内，就不画图了，抽象理解一下，我们需要加上 $dis(pre,x)+dis(x,nxt)-dis(pre,nxt)$。

- $pre$ 在 $x$ 子树内，$nxt$ 在 $z$ 子树内，我们需要加上 $dis(pre,x)+dis(x,nxt)-dis(pre,nxt)-dis(x,root)$，此处 $root$ 为根节点。

- $pre$ 在 $v$ 内，$nxt$ 在 $w$ 内，同情况一。

- $pre$ 在 $v$ 内，$nxt$ 在 $z$ 内，我们需要加上 $dis(pre,x)$。

我们将每种情况的加减都变为 $dis(pre,x)+dis(x,nxt)-dis(pre,nxt)$，情况一三不变，情况二少了 $x$ 到根的答案，情况四多算了 $dis(x,pre)$，发现这两种情况下我们如果加上 $dis(pre,nxt)$，答案就是正确答案的二倍，进一步拓展这个结论，通过拼接几种情况，我们最后需要加上 dfn 最小的到 dfn 最大的路径长度就能使得所有边正好被经过两次，这个可以自己去手动模拟一下，这种结论挺抽象的，可以类似环尾再走到环首。

还有上面说到取的不是最近点的问题，就是类似情况三的时候，子树 $z$ 上还有点距离 $x$ 更近，发现此时我们按照上述方法更新的话增加这个点和没有增加的路径长度是一样的，所以说对答案并不会产生影响。

用 ```set``` 维护特殊点，二分 dfn 序再算答案就好了，复杂度 $O(n\log n)$。

补：过了 [P3320](https://www.luogu.com.cn/problem/P3320) 这个结论应该会更好理解一些，就是走过去再从终点走回来，每条边都被覆盖两次，再除掉就好了。

```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define pr printf("\n")
#define pp printf(" ")
#define pii pair<ll,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(ll i = a ; i <= b ; i ++ )
#define Fo(a,i,b) for(ll i = a ; i >= b ;-- i  )
#define bug(x,y) (x<1||y<1||x>15||y>15)
using namespace std;
typedef long long ll;
typedef double db;
const int N=3e5+5,M=1e7+5;
inline void read(ll &opp){ll x=0,t=1;char ch;ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-'){t=-1;}ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}opp=x*t;return; }
inline void wr(ll x){if(x<0){putchar('-');x=-x;}if(x>9){wr(x/10);}putchar(x%10+'0');}
ll head[N],tot,n,m;
set<ll> st;
struct Graph{ll ver,nxt,w;}g[N<<1];
inline void add(ll x,ll y,ll z){g[++tot].ver=y,g[tot].nxt=head[x];g[tot].w=z;head[x]=tot;}
ll dep[N],fa[N],son[N],siz[N],top[N],rb[N],w[N],id[N],cnt,dist[N];
inline void dfs1(ll x,ll father,ll depth){
	dep[x]=depth;fa[x]=father;siz[x]=1;
	ll zson=-1;
	for(ll i=head[x];i;i=g[i].nxt){
		ll y=g[i].ver;if(y==father) continue;dist[y]=dist[x]+g[i].w; 
		dfs1(y,x,depth+1);siz[x]+=siz[y];
		if(siz[y]>zson) zson=siz[y],son[x]=y;
	}
}
inline void dfs2(ll x,ll nowtop){
	top[x]=nowtop;id[x]=++cnt;w[cnt]=x;
	if(!son[x]){rb[x]=cnt;return;}
	dfs2(son[x],nowtop);
	for(ll i=head[x];i;i=g[i].nxt){
		ll y=g[i].ver;if(y==fa[x]||y==son[x]) continue;
		dfs2(y,y);
	} 
	rb[x]=cnt;
}
inline ll lca(ll x,ll y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y);return y;
}
inline ll dis(ll x,ll y){return dist[x]+dist[y]-2*dist[lca(x,y)];}
signed main(){
	read(n);
	fo(1,i,n-1){ll u,v,w;read(u),read(v),read(w);add(u,v,w),add(v,u,w);}
	dfs1(1,0,1),dfs2(1,1);st.insert(-INF),st.insert(INF);
	ll sum=0;read(m);
	fo(1,i,m){
		char op;ll x;
		cin>>op;
		if(op=='+'){
			read(x);st.insert(id[x]);
			set<ll> ::iterator it=st.upper_bound(id[x]);
			ll nxt=(*it),las=(*(--(--it)));
//			if(nxt!=INF&&las!=-INF) wr(w[nxt]),pp,wr(w[las]),pp,wr(1145),pr;
			if(las!=-INF) sum+=dis(w[las],x);
			if(nxt!=INF) sum+=dis(x,w[nxt]);
			if(las!=-INF&&nxt!=INF) sum-=dis(w[las],w[nxt]);
		}
		if(op=='-'){
			read(x);st.erase(id[x]);
			set<ll> ::iterator it=st.upper_bound(id[x]);
			ll nxt=(*it),las=(*(--it));
			if(las!=-INF) sum-=dis(w[las],x);
			if(nxt!=INF) sum-=dis(x,w[nxt]);
			if(las!=-INF&&nxt!=INF) sum+=dis(w[las],w[nxt]);
		}
		if(op=='?'){
			if(st.size()<=3) wr(0),pr;
			else wr((sum+dis(w[(*(st.upper_bound(-INF)))],w[(*(--st.lower_bound(INF)))]))>>1),pr; 
		}
	}
	return 0;
}
``````

来个严格单 $\log n$ 做法。

首先建出静态 Top tree。

如何建出这个玩意呢？

仿照全局平衡二叉树的建法，先重链剖分一下，然后对于一个点的所有轻儿子全部收缩成一个簇，然后按照簇的大小带权分治，每次把左右区间的簇 rake 成一个，然后 rake 到重儿子所在簇上，再对重链按照簇大小（子树大小减去重儿子子树大小）带权分治，每次把左右区间 compress 成一个簇，再向上递归。由于这个过程中总是重量平衡的，所以建立出来的 Top tree 树高是 $O(\log n)$。

然后在 Top tree 上 dp。

具体而言，每个簇包含的点信息就是代表的联通子图中除了界点外的所有点，然后记录簇内白点最大距离与白点到两个界点最大距离，每次 compress 或者 rake 时将被删去的界点的信息合并到簇内，并将两个簇的路径合并起来，再将这个簇与被删去的界点关联起来，关于这个点的修改就从这个簇开始向上更新父亲的 dp 数组。

总复杂度是 $O(q \log n + n \log n)$ 的。

```cpp
#include<bits/stdc++.h>
#define int long long
//#define lowbit(x) (x&(-x))
using namespace std;
const int maxn = 2e5+114;
const int inf = 1e13+114;
struct node{
	int u,v,ans,maxu,maxv,id,dis;//簇内答案（不包括界点） 到界定的距离最大的白点的距离
	char type;
	//u 在上面 v 在下面
}cluster[maxn];
int n,m,col[maxn];
int pos[maxn],fa[maxn],ls[maxn],rs[maxn];
char type[maxn];//P 是边点 C 是 compress 点 R 是 rake 点
int root=1;//根簇
void compress(node x,node y,node &w){
    if(x.id==0||y.id==0) assert(0);
	//x 在上面 y 在下面
	w.ans=w.maxu=w.maxv=-inf;
	w.u=x.u,w.v=y.v;
	w.dis=x.dis+y.dis;
	w.ans=max(x.ans,y.ans);
	w.ans=max(w.ans,x.maxv+y.maxu);
    w.maxu=max(x.maxu,y.maxu+x.dis);
    w.maxv=max(x.maxv+y.dis,y.maxv);
    if(col[x.v]==0){
        w.ans=max(w.ans,max(x.maxv,y.maxu));
        w.ans=max(w.ans,0*1ll);
        w.maxu=max(w.maxu,x.dis);
        w.maxv=max(w.maxv,y.dis);
    }
	pos[x.v]=w.id;
	fa[x.id]=fa[y.id]=w.id;
	ls[w.id]=x.id;
	rs[w.id]=y.id;
	//cout<<"compress"<<w.u<<" "<<w.v<<" "<<w.ans<<'\n';
	w.type='C';
	root=w.id;
}
void rake(node x,node y,node &w){
    if(x.id==0||y.id==0) assert(0);
	//把 x rake 到 y 上
	w.ans=w.maxu=w.maxv=-inf;
	w.u=y.u,w.v=y.v;
	w.dis=y.dis;
	w.ans=max(x.ans,y.ans);
	w.ans=max(w.ans,x.maxu+y.maxu);
    w.maxu=max(x.maxu,y.maxu);
    w.maxv=max(x.maxu+y.dis,y.maxv);
    if(col[x.v]==0){
        w.ans=max(w.ans,max(x.maxv,y.maxu+x.dis));
        w.ans=max(w.ans,0*1ll);
        w.maxu=max(w.maxu,x.dis);
        w.maxv=max(w.maxv,x.dis+y.dis);
    }
	pos[x.v]=w.id;
	fa[x.id]=fa[y.id]=w.id;
	ls[w.id]=x.id;
	rs[w.id]=y.id;
	//cout<<"rake"<<w.u<<' '<<w.v<<' '<<w.ans<<'\n';
	w.type='R';
	root=w.id;
}
void update(int u){
    if(u==0) return ;
    if(cluster[u].type=='C'){
        compress(cluster[ls[u]],cluster[rs[u]],cluster[u]);
        update(fa[u]);
    }else{
        rake(cluster[ls[u]],cluster[rs[u]],cluster[u]);
        update(fa[u]);
    }
}
vector< pair<int,int> > E[maxn];
int father_pos[maxn];//一个点到其父亲的边的簇编号
int father[maxn];
int son[maxn],sz[maxn],tot;
vector<int> st[maxn];//重链上的点存到链顶
void dfs1(int u){
	sz[u]=1;
	for(pair<int,int> nxt:E[u]){
	    int v=nxt.first,w=nxt.second;
		if(v==father[u]) continue;
		father[v]=u;
		father_pos[v]=++tot;
		cluster[tot].u=u,cluster[tot].v=v,cluster[tot].id=tot,cluster[tot].dis=w,cluster[tot].ans=cluster[tot].maxu=cluster[tot].maxv=-inf;
		dfs1(v);
		if(sz[v]>sz[son[u]]) son[u]=v;
		sz[u]+=sz[v];
	}
}
void dfs2(int u,int tp){
	st[tp].push_back(u);
	if(son[u]!=0) dfs2(son[u],tp);
	for(pair<int,int> nxt:E[u]){
	    int v=nxt.first;
		if(v==father[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
//需要虚拟节点 n+1 作为根 只在第一次 dfs 以及最后根簇时调用
vector<int> vec[maxn];
vector<int> pre[maxn];
int solve(int l,int r,int u){
    if(l>r) return 0;
	if(l==r) return father_pos[vec[u][l]];
	int L=l,R=r;
	while(L+1<R){
		int mid=(L+R)>>1;
		if((pre[u][mid]-pre[u][l-1])*2<=(pre[u][r]-pre[u][l-1])) L=mid;
		else R=mid;
	}
	int mid=L;
	int lson=solve(l,mid,u);
	int rson=solve(mid+1,r,u);
	int res=++tot;
	cluster[tot].id=tot;
	rake(cluster[lson],cluster[rson],cluster[res]);
	return res;
}
int calc(int l,int r,int u){
    if(l>r) return 0;
    if(l==r) return father_pos[vec[u][l]];
	int L=l,R=r;
	while(L+1<R){
		int mid=(L+R)>>1;
		if((pre[u][mid]-pre[u][l-1])*2<=(pre[u][r]-pre[u][l-1])) L=mid;
		else R=mid;
	}
	int mid=L;
	int lson=calc(l,mid,u);
	int rson=calc(mid+1,r,u);
	int res=++tot;
    cluster[tot].id=tot;
	compress(cluster[lson],cluster[rson],cluster[res]);
	return res;
}
void dfs3(int u){
	for(int x:st[u]){
        if(son[x]==0) continue;
		pre[x].push_back(0);
		vec[x].push_back(0);
		for(pair<int,int> nxt:E[x]){
		    int v=nxt.first;
			if(v!=son[x]&&v!=father[x]){
				dfs3(v);
				//收缩 (x,v) 一个簇
				vec[x].push_back(v);
			}
		}
		//在对这些轻儿子簇按中点分治的方法合并起来
		for(int i=1;i<=vec[x].size()-1;i++){
			pre[x].push_back(pre[x][i-1]+sz[vec[x][i]]);
		}
		int rt=solve(1,vec[x].size()-1,x);
		if(rt!=0){
		    tot++;
		    cluster[tot].id=tot;
            rake(cluster[rt],cluster[father_pos[son[x]]],cluster[tot]);
            father_pos[son[x]]=tot;//rake 到重链上		    
		}
	}
	vec[u].clear();
	pre[u].clear();
	pre[u].push_back(0);
	vec[u].push_back(0);
	for(int x:st[u]){
		vec[u].push_back(x);
	}
	for(int i=1;i<=vec[u].size()-1;i++){
		pre[u].push_back(pre[u][i-1]+sz[father[vec[u][i]]]-sz[vec[u][i]]);
	}
	if(u!=1) father_pos[u]=calc(1,vec[u].size()-1,u);//把重链上的边 compress 成一条
	else father_pos[u]=calc(2,vec[u].size()-1,u);
	E[u].clear();
	E[u].push_back(make_pair(father[u],0));
	return ;
}
int sum;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=2;i<=n;i++){
        int u,v,c;
        cin>>u>>v>>c;
        E[u].push_back(make_pair(v,c));
        E[v].push_back(make_pair(u,c));
    }
    cin>>m;
    dfs1(1);
    dfs2(1,1);
    dfs3(1);
    while(m--){
        char opt;
        cin>>opt;
        if(opt=='C'){
            int x;
            cin>>x;
            sum-=col[x];
            col[x]^=1;
            sum+=col[x];
            update(pos[x]);
        }else{
            if(sum<n) cout<<max(max(cluster[root].ans,max((col[cluster[root].u]==0?max(0*1ll,cluster[root].maxu):-inf),(col[cluster[root].v]==0?max(0*1ll,cluster[root].maxv):-inf))),((col[cluster[root].u]==0&&col[cluster[root].v]==0)?cluster[root].dis:-inf))<<'\n';
            else cout<<"They have disappeared.\n";
        }
    }
	return 0;
}
```

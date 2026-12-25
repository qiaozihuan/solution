## 题目大意
给定一个网格，每个网格有一个等级与种类。给定两种操作：
- 给定一个值 $L$，从一个格子出发，不能经过等级超过 $L$ 的格子，询问最多能经过多少种类不同的格子。
- 修改一个格子的种类。
## 前置知识
带修莫队，克鲁斯卡尔重构树，倍增。
## 思路
注意的到修改操作只修改种类，等级永远是不变的。我们考虑用克鲁斯卡尔重构树。

如果要从一个点到另外一个点，那么他们的等级必须都小于当前的 $L$，所以两点的边权即为它们等级的最大值。

将相邻的点建完边后，我们按边权升序重构树。这颗重构树具有以下性质：
- 叶子节点就是原节点，而内部节点 $u$ 的权值 $val_u$ 就是使 $u$ 子树连通的最小等级上限。
- 内部节点的权值具有单调性。

所以如果从一个节点 $x$ 出发，当前等级限制为 $L$，那么他能够经过的种类数就是最高的权值不超过 $L$ 的内部节点的子树的叶子节点种类数。我们令这个内部节点为 $now$。

## 实现
如何找到这个 $now$ 呢？我们考虑用倍增！$fath_{i,j}$ 表示节点 $i$ 的第 $2^j$ 祖先。不断向上跳找到最高的权值等于小于 $L$ 的节点。

找到这个节点以后，如何维护他子树内的叶子节点不同的种类数呢？我们在重构树的时候给叶子节点的种类赋好值，然后内部节点的值就是零，到时候统计的时候跳过就好了。

子树嘛，我们不难想到 $\text{dfn}$ 序。对于节点 $u$ 的子树，它在 $\text{dfn}$ 上是连续的一段即从 $dfn_u$ 到 $dfn_u+sz_u-1$，其中 $sz_u$ 表示 $u$ 的子树大小。那么我们就可以将这个子树问题转会为区间问题。

现在就成了非常经典的莫队问题了，因为还有修改，那就用带修莫队。

具体的实现可以看我的代码。
## 代码参考与一些注意事项
::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int R,C,Q;
const int maxn=1e5+5;
int p[maxn],fath[maxn][21],ans[maxn];
int l[50005];
int id(int x,int y){
	return (x-1)*C+y;
}
struct node1{
	int u,v,w;
}edge[maxn];
int fa[maxn],edgecnt;
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
int cnt,val[maxn];
vector<int> tr[maxn];
bool cmp(node1 x,node1 y){
	return x.w<y.w;
}
struct node2{
	int l,r,t,id;
}ask[maxn];
struct node3{
	int pos,k;
}update[maxn];
int updatecnt,askcnt;
int lst[maxn],son[maxn],sz[maxn],dep[maxn],dfn[maxn],rk[maxn],dfncnt,flag[maxn];
void dfs1(int u,int last){
	fath[u][0]=last;
	lst[u]=last;
	dep[u]=dep[lst[u]]+1;
	sz[u]=1;
	for(int next:tr[u]){
		if(next==lst[u]) continue;
		dfs1(next,u);
		sz[u]+=sz[next];
	}
	int maxsz=0;
	for(int next:tr[u]){
		if(next==lst[u]) continue;
		if(sz[next]>maxsz){
			maxsz=sz[next];
			son[u]=next;
		}
	}
}
void dfs2(int u,int t){
	dfn[u]=++dfncnt;
	rk[dfncnt]=u;
	if(!son[u]) return ;
	dfs2(son[u],t);
	for(int next:tr[u]){
		if(next==lst[u]||next==son[u]) continue;
		dfs2(next,next);
	}
}
int block_sz;
bool cmp2(node2 x,node2 y){
	int blockx=x.l/block_sz,blocky=y.l/block_sz;
	if(blockx!=blocky) return blockx<blocky;
	int blockrx=x.r/block_sz,blockry=y.r/block_sz;
	if(blockrx!=blockry) return blockrx<blockry;
	return x.t<y.t;
}
int num[maxn],nowans;
void del(int x){
	num[p[rk[x]]]--;
	if(num[p[rk[x]]]==0&&p[rk[x]]) nowans--;
}
void add(int x){
	num[p[rk[x]]]++;
	if(num[p[rk[x]]]==1&&p[rk[x]]) nowans++;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0); 
	cin>>R>>C>>Q;
	for(int i=1;i<=R;i++){
		for(int j=1;j<=C;j++){
			cin>>l[id(i,j)];
            val[id(i,j)]=l[id(i,j)];
		}
	}
	for(int i=1;i<=R;i++){
		for(int j=1;j<=C;j++){
			cin>>p[id(i,j)];
		}
	}
	cnt=R*C;
	for(int i=1;i<=R;i++){
		for(int j=1;j<=C;j++){
			if(i+1<=R){
				edge[++edgecnt]={id(i+1,j),id(i,j),max(l[id(i+1,j)],l[id(i,j)])};
			}
			if(j+1<=C){
				edge[++edgecnt]={id(i,j+1),id(i,j),max(l[id(i,j+1)],l[id(i,j)])};
			}
		}
	}
	for(int i=1;i<maxn;i++) fa[i]=i;
	sort(edge+1,edge+1+edgecnt,cmp);
	for(int i=1;i<=edgecnt;i++){
		int fa_u=find(edge[i].u),fa_v=find(edge[i].v);
		if(fa_u!=fa_v){
			cnt++;
			fa[fa_u]=cnt;
			fa[fa_v]=cnt;
			tr[cnt].push_back(fa_u);
			tr[cnt].push_back(fa_v);
			tr[fa_u].push_back(cnt);
			tr[fa_v].push_back(cnt);
			val[cnt]=edge[i].w;
		}
	}
	block_sz=pow(cnt,2.0/3.0);
	dfs1(cnt,0);
	dfs2(cnt,cnt);
	for(int j=1;j<=20;j++){
		for(int i=1;i<=cnt;i++){
			fath[i][j]=fath[fath[i][j-1]][j-1];
		}
	}
	for(int i=1;i<=Q;i++){
		int op,x,y,z;
		cin>>op>>x>>y>>z;
		if(op==2){
			int now=id(y,x);
			for(int j=20;j>=0;j--){
				if(fath[now][j]&&val[fath[now][j]]<=z) now=fath[now][j];
			}
			++askcnt;
			if(l[id(y,x)]>z) flag[askcnt]=1;//特别注意
			ask[askcnt].l=dfn[now];
			ask[askcnt].r=dfn[now]+sz[now]-1;
			ask[askcnt].t=updatecnt;
			ask[askcnt].id=askcnt;
		}
		if(op==1){
			updatecnt++;
			update[updatecnt]={dfn[id(y,x)],z};
		}
	}
	sort(ask+1,ask+1+askcnt,cmp2);
	int nowl=1,nowr=0,nowt=0;
	for(int i=1;i<=askcnt;i++){
        if(flag[ask[i].id]==1) continue;
		int l=ask[i].l,r=ask[i].r;
		while(nowl>l) add(--nowl);
		while(nowr<r) add(++nowr);
		while(nowl<l) del(nowl++);
		while(nowr>r) del(nowr--);
		while(nowt<ask[i].t){
			nowt++;
			if(l<=update[nowt].pos&&update[nowt].pos<=r){
				del(update[nowt].pos);
				num[update[nowt].k]++;
				if(num[update[nowt].k]==1) nowans++;
			}
			swap(p[rk[update[nowt].pos]],update[nowt].k);
		}
		while(nowt>ask[i].t){
			if(l<=update[nowt].pos&&update[nowt].pos<=r){
				del(update[nowt].pos);
				num[update[nowt].k]++;
				if(num[update[nowt].k]==1) nowans++;
			}
			swap(p[rk[update[nowt].pos]],update[nowt].k);
			nowt--;
		}
		ans[ask[i].id]=nowans;
	}
	for(int i=1;i<=askcnt;i++){
		if(flag[i]) cout<<"0\n";
		else cout<<ans[i]<<"\n";
	}
	return 0;
}
```
::::
**不要把行和列弄反了，看题目看题目看题目。**

**不要忘记出发的那个格子也是要比较的。**

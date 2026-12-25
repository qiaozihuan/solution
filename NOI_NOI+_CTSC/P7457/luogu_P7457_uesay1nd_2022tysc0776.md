# 分析

观察数据范围发现 $V$ 很小，是一个可以枚举的范围，可以先枚举答案 $d$ ，然后将小于 $d$ 的边加入图中，询问的两个点第一次联通时记录当前答案 $d$ 即可。

但是发现不好维护删边，且本题无法正难则反（同时有加边和删边操作）。

（其实应该可以用 LCT 直接维护，时间复杂度 $O(nV\log n)$，但是常熟巨大且本蒟蒻不会）。

这种题目有一个很经典的 trick，发现加边和删边操作可以理解成某条边的作用时间是一段区间，所以可以尝试上线段树分治。

线段树按时间分治，然后将所有边的生效范围插入线段树中，例如一个生效时间在 $[1,3]$ 的边就会被插入到下图中划红线的节点上。

![图片](https://youke1.picui.cn/s1/2025/10/10/68e8605d4fbad.png)

然后直接便利线段树，进入一个节点就加入当前节点的边，离开时删除即可。这个操作可以利用可持久化并查集实现。

然后时间复杂度的话，每一条边会加入到 $O(\log n)$ 个区间，可持久化并查集的查询是 $O(\log n)$，然后的合并和分离都是 $O(1)$ 的，所以时间复杂度是 $O(nV \log^2 n)$ 的。（不过常熟**较**小） 

以上就是全部思路了。~（应该是最详细的了）~

## 实现（坑点）

1. 可持久化并查集在删除时只能删除最后一次操作，所以离开节点时的删除操作要反过来便利。

2. 请注意点下标从 0 开始。

3. 时间复杂度请注意一下实现，$O(nV\log^2 n)$ 不能再增加过多常数了。

### code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define lson x<<1
#define rson x<<1|1
#define fi first
#define se second
const int N=100010;
unordered_map<int,int> mp[N];
int n,Q,tot,ans[N];
struct Node{
	int op,x,y,z;
};
vector<Node> tr[N<<2];
vector<pair<int,int>> sta[N<<2];
pair<int,int> pr[N];
Node fxy[N];
inline void upd(int cl,int cr,int op,int u,int v,int w,int x=1,int l=1,int r=Q){
	if(cl<=l&&r<=cr){
		tr[x].push_back({op,u,v,w});
		return;
	}
	int mid=(l+r)>>1;
	if(mid>=cl) upd(cl,cr,op,u,v,w,lson,l,mid);
	if(mid<cr) upd(cl,cr,op,u,v,w,rson,mid+1,r);
}
int fa[N],siz[N];
int find(int x){
	return x==fa[x]?x:find(fa[x]);
}
inline void getans(int x,int xv,int l=1,int r=Q){
	int len=tr[x].size();
	for(int i=0;i<len;i++){
		if(tr[x][i].op) continue;
		if(tr[x][i].z<=xv){
			int fx=find(tr[x][i].x),fy=find(tr[x][i].y);
			if(fx==fy) continue;
			if(siz[fx]>siz[fy]) swap(fx,fy);
//			mp[tr[x][i].x][tr[x][i].y]=fx;
			sta[x].push_back({fx,fy});
			fa[fx]=fy;
			siz[fy]+=siz[fx];
		}
	}
	if(l==r){
		for(int i=0;i<len;i++){
			if(!tr[x][i].op) continue;
			int fx=find(tr[x][i].x),fy=find(tr[x][i].y);
			if(fx==fy){
				if(ans[tr[x][i].op]==-1)ans[tr[x][i].op]=xv;	
			}
		}
	}else{
		int mid=(l+r)>>1;
		getans(lson,xv,l,mid);
		getans(rson,xv,mid+1,r);
	}
	int top=sta[x].size();
	for(int i=top-1;i>=0;i--){
		fa[sta[x][i].fi]=sta[x][i].fi;siz[sta[x][i].se]-=siz[sta[x][i].fi];
	}
	sta[x].clear();
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>Q;
	memset(ans,0x3f,sizeof(ans));
	for(int i=1;i<=Q;i++){
		int op,x,y,z;
		cin>>op>>x>>y;
		x++;y++; 
		if(x>y) swap(x,y);
		if(op==0){
			cin>>z;
			mp[x][y]=++tot;
			pr[tot]={i,Q};fxy[tot]={i,x,y,z};
		}else if(op==1){
			pr[mp[x][y]].se=i-1;
		}else upd(i,i,i,x,y,0),ans[i]=-1;
	}
	for(int i=1;i<=tot;i++) upd(pr[i].fi,pr[i].se,0,fxy[i].x,fxy[i].y,fxy[i].z);
	for(int i=1;i<=n;i++) mp[i].clear(),fa[i]=i,siz[i]=1;
	for(int i=0;i<=10;i++){
		getans(1,i);
	}
	for(int i=1;i<=Q;i++) if(ans[i]<=10) cout<<ans[i]<<'\n';
	return 0;
}
```

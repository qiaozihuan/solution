整体二分板子题。

对每个询问二分答案 $mid$，然后就需要把路径中所有权值小于 $mid$ 的边升级，查看费用是否合法且升级后是否满足要求。

多组询问，我们考虑整体二分。对 $mid$ 排序然后单调加边修改，树链剖分与数据结构维护路径即可。

时间复杂度近似 $O(n \log ^3 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
//最大最小值...?
//这是什么，二分答案!
//考虑怎么做一个询问 
//二分最小值mid,将所有<mid的路径全部尝试修改
//所以对于一条路径，如果他直接的小于了mid,那么路径所有都要改
//考虑对所有路径进行树上差分，然后暴力修改，然后判断是否超出了某一条居民的要求
//考虑复杂度,O(q(nlogx+nln^2)),k=3(常数大)
//不是你玩我呢?
//但是，我们还有一个手段，整体二分
//把所有边排序，所有询问也按二分mid排序(升序),单调加边，然后使用数据结构维护
//时间O(nlgn^3+nlg^2)
//但我认为不会超时，因为树链剖分手段常数极其小，不会跑满，五秒足够也 
//优化二分上下界加上小卡常....
//思维已经清晰了,理一下要做的事 
//1.输入预处理，排序边(14:50 完成) 
//15:10t3
//15:40我回来了! 
//2.两次搜索，预处理剖分数组和线段树(15:52 完成)
//3.整体二分所有答案(16:32 完成) 
//4.输出(16:33 完成) 
//这是我一年前写的代码hhh
const int N=1e5+5;
struct Point{
	int v,val,id;//速度 
};
struct edge{
	int u,v,val,sj,w,id;//多个自己 
}w[N];
struct ques{
	int u,v,id;
	long long val,l,r,mid;
}wt[N];
vector <Point> e[N];
int n,m,pos[N],sz[N],son[N],top[N],f[N],de[N],a[N],b[N],cnt,dfn[N];
long long ans[N];
bool cmp(edge x,edge y){
	return x.val<y.val;
}
struct tree{
	long long minn,sum;
}c[N<<2];
inline void dfs(int u,int fa){
	sz[u]=1;
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(v==fa)continue;
		dfn[e[u][i].id]=v;
		f[v]=u;
		de[v]=de[u]+1;
		a[v]=e[u][i].val;
		dfs(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v])son[u]=v;
	}
}
inline void dfs1(int u,int fa){
	top[u]=fa;
	pos[u]=++cnt;
	b[cnt]=a[u];
	if(son[u]==0)return;
	dfs1(son[u],fa);
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v;
		if(v==f[u]||v==son[u])continue;
		dfs1(v,v);
	}
}
inline tree merge(tree x,tree y){
	tree ans;
	ans.minn=min(x.minn,y.minn);
	ans.sum=x.sum+y.sum;
	return ans;
}
inline void updata(int x){
	c[x]=merge(c[x<<1],c[x<<1|1]);
}
inline void build(int x,int l,int r){
	if(l==r){
		c[x].minn=b[l];
		c[x].sum=0ll;
		return;
	}
	int mid=(l+r)>>1;
	build(x<<1,l,mid);
	build(x<<1|1,mid+1,r);
	updata(x);
}
inline void change(int x,int l,int r,int s,long long k,long long z){
	if(l==r){
		c[x].minn=k;
		c[x].sum=z;
		return;
	}
	int mid=(l+r)>>1;
	if(s<=mid)change(x<<1,l,mid,s,k,z);
	else change(x<<1|1,mid+1,r,s,k,z);
	updata(x);
}
inline tree query(int x,int l,int r,int s,int t){
	if(l>=s&&r<=t)return c[x];
	int mid=(l+r)>>1;
	if(s>mid)return query(x<<1|1,mid+1,r,s,t);
	else{
		if(t<=mid)return query(x<<1,l,mid,s,t);
		return merge(query(x<<1,l,mid,s,t),query(x<<1|1,mid+1,r,s,t));
	}
}
inline void addedge(int u,int v,int w,int id){
	e[u].push_back((Point){v,w,id});
}
inline tree queryx(int x,int y){
	tree ans;
	int flag=(x==2)&&(y==4);
	ans.minn=1145141919810ll,ans.sum=0;
//	cout << x << " " << y << "\n";
	while(top[x]!=top[y]){
		if(de[top[x]]<de[top[y]])swap(x,y);
//		cout << pos[top[x]] << " " << pos[x] << "\n";
		ans=merge(ans,query(1,1,cnt,pos[top[x]],pos[x]));
		x=f[top[x]];
	}
//	cout << "lile\n";
	if(x==y)return ans;
	if(de[x]<de[y])swap(x,y);
//	if(flag)cout << query(1,1,cnt,pos[y],pos[y]).minn << " " << query(1,1,cnt,pos[x]-1,pos[x]-1).minn << " "<<query(1,1,cnt,pos[y],pos[x]-1).minn << "\n";
	ans=merge(ans,query(1,1,cnt,pos[y]+1,pos[x]));
	return ans;
} 
bool cmp1(ques x,ques y){
	return x.mid<y.mid;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for(int i = 1;i < n;i++){
		cin >> w[i].u >> w[i].v >> w[i].val >> w[i].sj >> w[i].w;
		w[i].id=i;
		addedge(w[i].u,w[i].v,w[i].val,i);
		addedge(w[i].v,w[i].u,w[i].val,i);
	}
	sort(w+1,w+n,cmp);
	cin >> m;
	for(int i = 1;i <= m;i++){
		cin >> wt[i].u >> wt[i].v >> wt[i].val;
		wt[i].id=i;
	}
	dfs(1,0);
	dfs1(1,1);
	build(1,1,cnt);	
	int logn=0;
	for(int i = 1;i <= m;i++)wt[i].l=queryx(wt[i].u,wt[i].v).minn;
	for(int i = 1;i < n;i++)change(1,1,cnt,pos[dfn[w[i].id]],w[i].w,w[i].sj);
	for(int i = 1;i <= m;i++){
		wt[i].r=queryx(wt[i].u,wt[i].v).minn;
		int lg=log2(wt[i].r-wt[i].l+1ll)+1;
		logn=max(logn,lg);
	}
	while(logn--){
		for(int i = 1;i <= m;i++)wt[i].mid=(wt[i].l+wt[i].r)>>1;
		sort(wt+1,wt+1+m,cmp1);
		int l=1;
		build(1,1,cnt);
		for(int i = 1;i <= m;i++){
			while(l<n&&w[l].val<wt[i].mid){
				int id=dfn[w[l].id];
				change(1,1,cnt,pos[id],w[l].w,w[l].sj);
				l++;
			}
			tree val=queryx(wt[i].u,wt[i].v);
			if(wt[i].mid<=val.minn&&val.sum<=wt[i].val){
				ans[wt[i].id]=wt[i].mid;
				wt[i].l=wt[i].mid+1;
			}
			else wt[i].r=wt[i].mid-1;
		}
	}
	for(int i = 1;i <= m;i++)cout << ans[i] << "\n";
	return 0;
}
```

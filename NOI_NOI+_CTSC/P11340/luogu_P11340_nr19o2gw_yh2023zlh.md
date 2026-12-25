轮椅数据结构拯救 OIer ！

---

这里介绍一种思维量小但时间复杂度稍劣的算法。

显然，题目所谓“排名”是一种序，不难想到建一条链表示可打败（排名靠前指向排名靠后）。

我们把图画出来，就是这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/km0lvfx0.png)

不难想到把建边变成区间推平。这个可以用线段树维护。

区间推平是不可逆的，所以不能直接删，考虑用线段树分治回滚，每次加入一个点，判断与其相邻节点是否逆方向。

这样是 $O(n\log^2 n)$ 的，因为区间推平不用下传懒标记，所以常数较小，[我的提交](https://www.luogu.com.cn/record/273797277)时间峰值为 284 ms，比一些 $O(n\log n)$ 的还快。

```cpp
#include<bits/stdc++.h>
#define tv t_[pos].v
#define pii pair<int,int>
using namespace std;
const int N=1e5+7;
int n,m,q,idx,qus[N],opt,x,u,v,c,la[N],vis[N],vis_[N];
stack<int> s;
struct stu{
	int x,y,z;
}a[N];
struct node{
	int l,r,c;
	vector<stu> v;
}t[N*2],t_[N*2];
inline int init(int l,int r,node t[]){
	int mid=l+r>>1,pos=++idx;
	if(l==r) return pos;
	t[pos].l=init(l,mid,t),t[pos].r=init(mid+1,r,t);
	return pos;
}
inline void add(int l,int r,int x,int y,stu p,int pos){
	int mid=l+r>>1;
	if(l==x&&r==y){
		t_[pos].v.push_back(p);
		return;
	}
	if(y<=mid) add(l,mid,x,y,p,t_[pos].l);
	else if(x>mid) add(mid+1,r,x,y,p,t_[pos].r);
	else add(l,mid,x,mid,p,t_[pos].l),add(mid+1,r,mid+1,y,p,t_[pos].r);
}
inline void up(int pos){
	if(!t[pos].c&&t[t[pos].l].c&&t[t[pos].r].c){
		s.push(pos),t[pos].c=1; 
	}
}
inline void modi(int l,int r,int x,int y,int pos){
	if(x>y||t[pos].c) return;
	int mid=l+r>>1;
	if(l==x&&r==y){
		s.push(pos),t[pos].c=1;
		return;
	}
	if(y<=mid) modi(l,mid,x,y,t[pos].l);
	else if(x>mid) modi(mid+1,r,x,y,t[pos].r);
	else modi(l,mid,x,mid,t[pos].l),modi(mid+1,r,mid+1,y,t[pos].r);
	up(pos);
}
inline bool ask(int l,int r,int k,int pos){
	if(!k||t[pos].c) return 1;
	int mid=l+r>>1;
	if(l==r) return 0;
	if(k<=mid) return ask(l,mid,k,t[pos].l);
	else return t[t[pos].l].c&&ask(mid+1,r,k,t[pos].r);
}
inline void dfs(int l,int r,int pos){
	int mid=l+r>>1,tmp=s.size();
	for(int i=0;i<tv.size();i++){
		stu u=tv[i];
		vis[u.y]=u.x,vis_[u.z]=u.x;
		if(vis[u.y-1]) modi(1,n,u.x,vis[u.y-1]-1,1);
		if(vis[u.y+1]) modi(1,n,vis[u.y+1],u.x-1,1);
		if(vis_[u.z-1]) modi(1,n,u.x,vis_[u.z-1]-1,1);
		if(vis_[u.z+1]) modi(1,n,vis_[u.z+1],u.x-1,1);
	}
	if(l==r){
		if(qus[l]) cout<<(ask(1,n,qus[l]-1,1)?"DA\n":"NE\n");
	}
	else dfs(l,mid,t_[pos].l),dfs(mid+1,r,t_[pos].r);
	while(s.size()>tmp) t[s.top()].c=0,s.pop();
	for(int i=0;i<tv.size();i++){
		stu u=tv[i];
		vis[u.y]=vis_[u.z]=0;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	init(0,q,t_),idx=0,init(1,n,t);
	for(int i=1;i<=n;i++) cin>>x,a[x].x=i;
	for(int i=1;i<=n;i++) cin>>x,a[x].y=i;
	for(int i=1;i<=n;i++) cin>>x,a[x].z=i;
	for(int i=1;i<=q;i++){
		cin>>opt;
		if(opt==1) cin>>x,qus[i]=a[x].x;
		else{
			cin>>c>>u>>v,add(0,q,la[u],i-1,a[u],1);
			add(0,q,la[v],i-1,a[v],1);
			if(c==1) swap(a[u].x,a[v].x);
			else if(c==2) swap(a[u].y,a[v].y);
			else swap(a[u].z,a[v].z);
			la[u]=la[v]=i;
		}
	}
	for(int i=1;i<=n;i++) add(0,q,la[i],q,a[i],1);
	dfs(0,q,1);
	return 0;
}
```

---

本题也可以用区间加与最小值维护。不过碰到其他麻烦一些的题，这个方法或许是赛场速切的好手段。

[CF2147F](https://www.luogu.com.cn/problem/CF2147F)

[CF1270H](https://www.luogu.com.cn/problem/CF1270H)

笔者都做了一遍，保证此方法可以通过。

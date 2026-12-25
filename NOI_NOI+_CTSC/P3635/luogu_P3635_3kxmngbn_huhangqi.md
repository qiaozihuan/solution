[博客](https://www.cnblogs.com/zloi-hhq/p/19801473)

题目要求计算覆盖面积。

考虑如何计算两个苦无是否会相撞，又会在什么时候相撞。

如果两个方向分别向上下方向那么需要满足 $x$ 坐标相等。

两个相遇时消耗的时间为两个的 $y$ 坐标差值的一半（简单的相遇问题）。

左右方向同理可得。

然后考虑如果一个向下，一个向左，那么怎么判断是否会相遇。

我们先假设相撞的点为 $(x,y)$，经过的时间为 $t$。

那么向北原本处于 $(x,y+t)$，向东的原本处于 $(x-t,y)$。

那么不难发现，我们需要保证这两个点的横坐标纵坐标差相等，并且方向要正确。

移项发现需要满足 $y-x$ 的值相等时才有机会相撞。

其它的也用类似的方法推理即可。

那么我们把所有相撞方式分为 $6$ 种，然后把有机会相撞的都给塞到一个 set 或者链表中。

按照横坐标或者纵坐标的值排序，显然相邻的两个更快相撞，并且如果两个无法相撞，那么两个可以看作两个需要反方向移动才能撞到，那么自然不用考虑越过这两个的点相撞。

判断能否相撞有直接枚举所有情况判断的笨方法，但实际上也可以改一下时间计算方法，如果计算出是负数或者方向相等则不会相撞，这样大概可以简化代码。

那么我们判断每个相邻的能否相撞，如果是，那么就加入一个小根堆中，每次把最小的取出来，进行修改即可。

注意多个撞到一起的情况也要考虑。

那么我们直接使用时间来计算，还需要关注小数点的存在。

那么我们就把所有时间先乘上二即可。

处理完后再除以二。

然后我们将其看作一个矩形，用求矩形面积并的方法即可求出最后答案。

::::success[代码（略长）]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int H,W,n,fir[6],idd;
struct P{
	int x,y,d;
}a[100005];
map<int,int> mp[6];
struct Q{
	int op,x,id;
	bool friend operator<(Q a,Q b){
		if(a.x==b.x)return a.id<b.id;
		return a.x<b.x;
	}
};
multiset<Q> s[300005];
void add(int x,int op){
	int id;
	if(op==0)id=a[x].y;
	else if(op==1)id=a[x].x;
	else if(op==2)id=a[x].x-a[x].y;
	else if(op==3)id=a[x].x+a[x].y;
	else if(op==4)id=a[x].x+a[x].y;
	else if(op==5)id=a[x].x-a[x].y;
	if(!mp[op][id])mp[op][id]=++idd;
	int p=mp[op][id];
	s[p].insert({op,(op!=0?a[x].y:a[x].x),x});
}
struct R{
	int op;
	Q x,y;
	int t;
	bool friend operator<(R a,R b){
		return a.t>b.t;
	}
};
priority_queue<R> q;
bool check(int op,Q x,Q y){
	if(op==0&&a[x.id].d==0&&a[y.id].d==2)return true;
	if(op==1&&a[x.id].d==3&&a[y.id].d==1)return true;
	if(op==2&&a[x.id].d==0&&a[y.id].d==1)return true;
	if(op==3&&a[x.id].d==3&&a[y.id].d==0)return true;
	if(op==4&&a[x.id].d==2&&a[y.id].d==1)return true;
	if(op==5&&a[x.id].d==3&&a[y.id].d==2)return true;
	return false;
}
void join(int i,Q la,Q j){
	if(la.id==-1)return;
	if(check(j.op,la,j)){
		q.push((R){i,la,j,(j.op<2?(j.x-la.x):(2*(j.x-la.x)))});
	}
}
void build(){
	for(int i=1;i<=idd;i++){
		Q la={-1,-1,-1};
		for(Q j:s[i]){
			join(i,la,j);
			la=j;
		}
	}
}
int dis[100005];
void del(int id,Q x){
	if(s[id].find(x)==s[id].end())return;
	auto it=s[id].find(x);
	Q t1,t2;
	if(it!=s[id].begin()){
		it--;
		t1=*it;
		it++;
		it++;
		if(it!=s[id].end()){
			t2=*it;
			join(id,t1,t2);
		}
		it--;
	}
	s[id].erase(it);
}
struct L{
	int op,x,l,r;
}b[200005];
int cntt;
int tmp[200005],cnt;
struct ST{
	int c[800005],mi[800005],tag[800005];
	#define ls p<<1
	#define rs p<<1|1
	void Tag(int p,int v){
		tag[p]+=v;
		mi[p]+=v;
	}
	void pushdown(int p){
		if(tag[p]){
			Tag(ls,tag[p]);
			Tag(rs,tag[p]);
			tag[p]=0;
		}
	}
	void pushup(int p){
		mi[p]=min(mi[ls],mi[rs]);
		c[p]=0;
		if(mi[p]==mi[ls])c[p]+=c[ls];
		if(mi[p]==mi[rs])c[p]+=c[rs];
	}
	void change(int p,int l,int r,int L,int R,int v){
		if(l>=L&&r<=R)return Tag(p,v);
		pushdown(p);
		int mid=l+r>>1;
		if(mid>=L)change(ls,l,mid,L,R,v);
		if(mid<R)change(rs,mid+1,r,L,R,v);
		pushup(p);
	}
	void build(int p,int l,int r){
		tag[p]=0;
		if(l==r){
			c[p]=tmp[l+1]-tmp[l];
			mi[p]=tag[p]=0;
			return;
		}
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
}seg;
bool cmp(L a,L b){
	if(a.x==b.x)return a.op>b.op;
	return a.x<b.x;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>W>>H>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y>>a[i].d;
		if(a[i].d==0)add(i,0),add(i,2),add(i,3),dis[i]=W-a[i].x<<1;
		if(a[i].d==1)add(i,1),add(i,2),add(i,4),dis[i]=a[i].y-1<<1;
		if(a[i].d==2)add(i,0),add(i,4),add(i,5),dis[i]=a[i].x-1<<1;
		if(a[i].d==3)add(i,1),add(i,3),add(i,5),dis[i]=H-a[i].y<<1;
	}
	build();
	while(!q.empty()){
		R u=q.top();
		q.pop();
		if(dis[u.x.id]<u.t||dis[u.y.id]<u.t){
			if(dis[u.x.id]<u.t)del(u.op,u.x);
			if(dis[u.y.id]<u.t)del(u.op,u.y);
			continue;
		}
		del(u.op,u.x),del(u.op,u.y);
		dis[u.x.id]=dis[u.y.id]=u.t;
	}
	for(int i=1;i<=n;i++)dis[i]=(dis[i]+1)/2;
	for(int i=1;i<=n;i++){
		if(a[i].d==0)tmp[++cntt]=a[i].y,tmp[++cntt]=a[i].y+1,b[++cnt]={1,a[i].x,a[i].y,a[i].y},b[++cnt]={-1,a[i].x+1+dis[i],a[i].y,a[i].y};
		if(a[i].d==1)tmp[++cntt]=a[i].y+1,tmp[++cntt]=a[i].y-dis[i],b[++cnt]={1,a[i].x,a[i].y-dis[i],a[i].y},b[++cnt]={-1,a[i].x+1,a[i].y-dis[i],a[i].y};
		if(a[i].d==2)tmp[++cntt]=a[i].y,tmp[++cntt]=a[i].y+1,b[++cnt]={1,a[i].x-dis[i],a[i].y,a[i].y},b[++cnt]={-1,a[i].x+1,a[i].y,a[i].y};
		if(a[i].d==3)tmp[++cntt]=a[i].y,tmp[++cntt]=a[i].y+dis[i]+1,b[++cnt]={1,a[i].x,a[i].y,a[i].y+dis[i]},b[++cnt]={-1,a[i].x+1,a[i].y,a[i].y+dis[i]};
	}
	sort(tmp+1,tmp+cntt+1);cntt=unique(tmp+1,tmp+cntt+1)-tmp-1;
	for(int i=1;i<=cnt;i++){
		b[i].l=lower_bound(tmp+1,tmp+cntt+1,b[i].l)-tmp;
		b[i].r=upper_bound(tmp+1,tmp+cntt+1,b[i].r)-tmp-1;
	}
	sort(b+1,b+cnt+1,cmp);
	seg.build(1,1,cntt-1);
	int res=0;
	for(int i=1;i<=cnt;i++){
		if(i!=1){
			if(seg.mi[1]==0)res+=(b[i].x-b[i-1].x)*(tmp[cntt]-tmp[1]-seg.c[1]);
			else res+=(b[i].x-b[i-1].x)*(tmp[cntt]-tmp[1]);
		}
		seg.change(1,1,cntt-1,b[i].l,b[i].r,b[i].op);
	}
	cout<<res;
	return 0;
}
``````
::::

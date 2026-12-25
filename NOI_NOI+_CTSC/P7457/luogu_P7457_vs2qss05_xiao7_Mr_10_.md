这个问题实际上就是货车运输加强版，多了一个删掉边的操作。

先考虑暴力做法，枚举一个上限值。把所有不超过这个值的边都加入然后再解决问题。

我们不用 LCT 很难维护删边。考虑转化为出现的时间，删边就相当于结尾，加入相当于起始。

这样就把所有的操作转化为了边的出现时间段。

然后使用线段树分治算法即可。

具体的，枚举上限值，然后进行线段树分治，如果查询两点合法就计入答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+5;
struct Point{
	int x,y;
	bool operator <(const Point &a)const{
		return x==a.x?y<a.y:x<a.x;
	}
};
struct edge{
	int x,y,val;
};
vector <edge> e[N<<1];
map <Point,pair<int,int> > mp;
struct ques{
	int op,x,y,val;
}wt[N];
int n,m,f[N],siz[N],top,s[N],ans[N],op,tlhdl;
void insert(int x,int l,int r,int s,int t,Point k,int tag){
	if(l>=s&&r<=t){
		edge tmp=(edge){k.x,k.y,tag};
		e[x].push_back(tmp);
		return;
	}
	int mid=(l+r)>>1;
	if(s<=mid)insert(x<<1,l,mid,s,t,k,tag);
	if(t>mid)insert(x<<1|1,mid+1,r,s,t,k,tag);
}
int getf(int u){
	if(f[u]==u)return u;
	return getf(f[u]);
}
void merge(int x,int y){
	x=getf(x),y=getf(y);
	if(siz[x]<siz[y])swap(x,y);
	s[++top]=y;
	if(x!=y)siz[x]+=siz[y];
	f[y]=x;
}
void del(){
	int x=s[top];
	if(f[x]!=x)siz[f[x]]-=siz[x];
	f[x]=x;
	top--;
}
int ans1[N];
void dfs(int x,int l,int r,int val){
	int last=top;
	for(int i = 0;i < e[x].size();i++)if(e[x][i].val<=val)merge(e[x][i].x,e[x][i].y);
	if(l==r){
		if(ans1[l]<0&&getf(wt[l].x)==getf(wt[l].y)&&wt[l].op==2)
			ans1[l]=val;
	}
	else{
		int mid=(l+r)>>1;
		dfs(x<<1,l,mid,val);
		dfs(x<<1|1,mid+1,r,val);
	}
	while(last<top)del();
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for(int i = 1;i <= m;i++){
		cin >> wt[i].op >> wt[i].x >> wt[i].y;
		if(wt[i].x>wt[i].y)swap(wt[i].x,wt[i].y);
		Point tmp=(Point){wt[i].x,wt[i].y};
		if(wt[i].op==0){
			cin >> wt[i].val;
			mp[tmp]=make_pair(i,wt[i].val);
		}
		else if(wt[i].op==1)insert(1,1,m,mp[tmp].first,i-1,tmp,mp[tmp].second),mp[tmp].first=-1;
	}
	memset(ans1,-1,sizeof(ans1));
	for(int i = 1;i <= m;i++){
		Point tmp=(Point){wt[i].x,wt[i].y};
		if(mp[tmp].first!=-1&&wt[i].op==0)insert(1,1,m,mp[tmp].first,m,tmp,mp[tmp].second);
	}
	for(int i = 1;i <= n;i++)siz[i]=1,f[i]=i;
	for(int j = 0;j <= 10;j++)dfs(1,1,m,j);
	for(int i = 1;i <= m;i++)
		if(wt[i].op==2)
			cout << ans1[i] << "\n";
	return 0;
}
```

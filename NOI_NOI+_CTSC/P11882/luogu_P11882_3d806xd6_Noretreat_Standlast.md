想到做法不太难，但实现搞了我半天，最后还被卡常了。（个人线段树写法常数比较大，最后改成了正常线段树才过的）

看到绝对众数，套路性的想到摩尔投票法。考虑如何维护摩尔投票。

因为我们是先做完所有操作再查询，我们拍一颗二维线段树上去，这颗二维线段树维护所有**完全包含了**当前区间的操作进行摩尔投票后的结果。

然后当你进行修改的时候，和正常线段树一样的跑，如果有一个区间**被完全包含**，就直接和这个区间上原本的结果进行合并。

单点查询就是你把路径上的所有结果拉出来再来一次摩尔投票，往下找的时候递归即可。

然后摩尔投票维护完了还有检查，这部分你弄个二维树状数组，对每个颜色做一下就行，注意清空。

本做法常数巨大，建议谨慎食用。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,id[1005][1005],ans[1005][1005];long long sum[1005][1005];//,SUM[1005][1005];
struct node{int x,y,X,Y,c,k;}que[1000005];
vector<pair<int,int> > v[1000005];
vector<node> cz[1000005];
struct BIT{
	long long t[1005][1005];
	void update(int x,int y,long long val){
		for(int i=x; i<=n; i+=(i&-i)) for(int j=y; j<=n; j+=(j&-j)) t[i][j]+=val;
		return;
	}
	long long query(int x,int y){
		long long ans=0;
		for(int i=x; i; i-=(i&-i)) for(int j=y; j; j-=(j&-j)) ans+=t[i][j];
		return ans;
	}
	void update(int x,int y,int X,int Y,int val){update(X+1,Y+1,val),update(X+1,y,-val),update(x,Y+1,-val),update(x,y,val);return;}
}T;
struct Segmenttree1{
	int qx,qy;long long val;int pos;
	struct node{long long val;int pos;}t[4005];
	void addtag(int cur,long long val,int pos){
		if(t[cur].pos==pos) t[cur]=(node){t[cur].val+val,pos};
		else if(val<t[cur].val) t[cur].val-=val;
		else t[cur]=(node){val-t[cur].val,pos};
		return;
	}//维护摩尔投票的结果
	void pushdown(int cur){addtag(cur<<1,t[cur].val,t[cur].pos),addtag(cur<<1|1,t[cur].val,t[cur].pos),t[cur].val=t[cur].pos=0;return;}
	void update(int cur,int lt,int rt){
		if(lt>=qx&&rt<=qy) {return addtag(cur,val,pos);}//区间被包含，直接合并
		int mid=lt+rt>>1;pushdown(cur);
		if(mid>=qx) update(cur<<1,lt,mid);
		if(mid+1<=qy) update(cur<<1|1,mid+1,rt);
		return;
	}
	pair<long long,int> query(int cur,int lt,int rt){
		// cout<<"what"<<cur<<' '<<lt<<' '<<rt<<' '<<qx<<'\n';
		if(lt==rt&&rt==qx) {return make_pair(t[cur].val,t[cur].pos);}
		int mid=lt+rt>>1;pushdown(cur);
		if(mid>=qx) return query(cur<<1,lt,mid);
		return query(cur<<1|1,mid+1,rt);
	}
};
struct Segmenttree2{
	int qx1,qy1,qx2,qy2,pos;long long val;
	Segmenttree1 T[4005];
	void update(int cur,int lt,int rt){
		if(lt>=qx1&&rt<=qy1) {T[cur].qx=qx2,T[cur].qy=qy2,T[cur].val=val,T[cur].pos=pos;return T[cur].update(1,1,n);}//完全包含了，直接合并。
		int mid=lt+rt>>1;
		if(mid>=qx1) update(cur<<1,lt,mid);
		if(mid+1<=qy1) update(cur<<1|1,mid+1,rt);
		return;
	}
	pair<long long,int> query(int cur,int lt,int rt){
		if(lt==rt&&rt==qx1) {T[cur].qx=qy1;return T[cur].query(1,1,n);}
		T[cur].qx=qy1;
		pair<long long,int> p=T[cur].query(1,1,n);
		int mid=lt+rt>>1;
		pair<long long,int> nxt;
		if(mid>=qx1) nxt=query(cur<<1,lt,mid);
		else nxt=query(cur<<1|1,mid+1,rt);
		if(p.second==nxt.second) return make_pair(p.first+nxt.first,p.second);
		else if(p.first>nxt.first) return make_pair(p.first-nxt.first,p.second);
		else return make_pair(nxt.first-p.first,nxt.second);
	}
}T2;
void init(){
	for(int i=1; i<=q; i++){
		T2.qx1=que[i].x,T2.qy1=que[i].X,T2.qx2=que[i].y,T2.qy2=que[i].Y,T2.val=que[i].k,T2.pos=que[i].c;
		T2.update(1,1,n);
	}
	// cout<<T2.query(1,1,n,1,1).second;
	for(int i=1; i<=n; i++) for(int j=1; j<=n; j++){T2.qx1=i,T2.qy1=j;id[i][j]=T2.query(1,1,n).second;}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q;
	for(int i=1; i<=q; i++){
		cin>>que[i].x>>que[i].y>>que[i].X>>que[i].Y>>que[i].c>>que[i].k;
		sum[que[i].X+1][que[i].Y+1]+=que[i].k;
		sum[que[i].x][que[i].Y+1]-=que[i].k;
		sum[que[i].X+1][que[i].y]-=que[i].k;
		sum[que[i].x][que[i].y]+=que[i].k;
	}
	for(int i=1; i<=n; i++) for(int j=1; j<=n; j++) sum[i][j]+=sum[i-1][j]+sum[i][j-1]-sum[i-1][j-1];
	init();
	// return 0;
	memset(ans,-1,sizeof ans);
	for(int i=1; i<=n; i++) for(int j=1; j<=n; j++) v[id[i][j]].push_back({i,j});
	for(int i=1; i<=q; i++) cz[que[i].c].push_back(que[i]);
	for(int col=1; col<=q; col++){
		for(auto p:cz[col]) T.update(p.x,p.y,p.X,p.Y,p.k);
		for(auto p:v[col]){
			if(T.query(p.first,p.second)*2>sum[p.first][p.second]) ans[p.first][p.second]=col;
			else ans[p.first][p.second]=-1;
		}
		for(auto p:cz[col]) T.update(p.x,p.y,p.X,p.Y,-p.k);
	}
	for(int i=1; i<=n; i++,cout<<'\n') for(int j=1; j<=n; j++) cout<<ans[i][j]<<' ';
	return 0;
}
```

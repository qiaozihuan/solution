### 题目大意

我们有一个动态修改的带权图，每一次修改操作就是连接边或删除边。我们要查询的是两点之间权值最大值最小的一条路径。注意：**边权 $0\le w\le 10$**。

### 思路

我们发现这个题目边权这么小，考虑枚举从小到大答案。先把操作离线下来，枚举答案。然后我们在时间线段树上加边，之后我们对询问操作分治，使用**可撤销并查集**来维护连通性，就可以求出答案了。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
struct event{
	int op,u,v,w,i;
}ev[N];
struct qevent{
	int u,v,qi,i;
}qe[N],lct[N],rct[N];
struct uevent{
	int u,v;
}qu[N];
int n,m,ans[N],rlt[N];
int maxW;
int qec;
// can_undo_dsu
int fa[N],rk[N];
int top;
pair<int,int>stk[N];
int find(int x){
	return(x==fa[x])?x:find(fa[x]);
}
void del(int x){
	while(top>x){
		auto v=stk[top--];
		fa[v.first]=v.first;
		rk[v.first]=v.second;
	}
	return;
}
void join(int u,int v){
	u=find(u),v=find(v);
	if(!(u^v)) return;
	if(rk[u]<rk[v]) swap(u,v);
	fa[v]=u;
	stk[++top]={v,rk[v]};
	if(rk[u]==rk[v]) stk[++top]={u,++rk[u]};
	return;
}
// segment_tree
vector<int>ins[N<<2];
int psc;
void update(int p,int l,int r,int ql,int qr,int upp){
	if(ql<=l&&r<=qr){
		ins[p].push_back(upp);
		return;
	}
	int mid=(l+r)>>1;
	if(ql<=mid)
		update(p<<1,l,mid,ql,qr,upp);
	if(qr>mid)	
		update(p<<1|1,mid+1,r,ql,qr,upp);
	return;
}
// solve
unordered_map<int,int>rvisT[N];
void rec(int p,int l,int r,int ql,int qr){
	if(ql>qr) return;
	int cur=top;
	for(auto v:ins[p])
		join(qu[v].u,qu[v].v);
	if(l==r){
		for(int i=ql;i<=qr;i++)
			ans[qe[i].i]=!(find(qe[i].u)^find(qe[i].v));
		return;
	}
	int mid=(l+r)>>1,lc=0,rc=0;
	for(int i=ql;i<=qr;i++){
		if(qe[i].qi<=mid)
			lct[++lc]=qe[i];
		else
			rct[++rc]=qe[i];
	}
	for(int i=1;i<=lc;i++) qe[ql+i-1]=lct[i];
	for(int i=1;i<=rc;i++) qe[ql+i+lc-1]=rct[i];
	rec(p<<1,l,mid,ql,ql+lc-1);
	rec(p<<1|1,mid+1,r,ql+lc,qr);
	del(cur);
	return;
}
int main(){
	// ios::sync_with_stdio(0);
	// cin.tie(0);
	// cout.tie(0);
	memset(rlt,-1,sizeof(rlt));
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		ev[i].i=i;
		cin>>ev[i].op>>ev[i].u>>ev[i].v;
		ev[i].u++,ev[i].v++;
		if(ev[i].u>ev[i].v)
			swap(ev[i].u,ev[i].v);
		if(!ev[i].op)
			cin>>ev[i].w;	
		maxW=max(maxW,ev[i].w);
	}
	for(int rw=0;rw<=maxW;rw++){
		for(int i=1;i<=n;i++)
			fa[i]=i,
			rk[i]=1,
			rvisT[i].clear();
		for(int i=1;i<=(m<<2);i++)
			ins[i].clear();
		qec=0;
		top=0;
		psc=0;
		for(int i=1;i<=m;i++){
			int u=ev[i].u,v=ev[i].v,w=ev[i].w;
			if(!ev[i].op&&w<=rw)
				rvisT[u][v]=i;
			else if(ev[i].op==1&&rvisT[u][v]){
				update(1,1,m,rvisT[u][v],i,++psc);
				qu[psc]={u,v};
				rvisT[u][v]=0;
			}else if(ev[i].op==2)
				qe[++qec]={u,v,i,qec};
		}	
		for(int i=1;i<=n;i++)for(auto p:rvisT[i])if(p.second){
			update(1,1,m,p.second,m,++psc);
			qu[psc]={i,p.first};
		}
		rec(1,1,m,1,qec);
		for(int i=1;i<=qec;i++){
			if(ans[i]&&!(~rlt[i])) rlt[i]=rw;
			ans[i]=0;
		}
	}
	for(int i=1;i<=qec;i++)
		cout<<rlt[i]<<"\n";
	return 0;
}
```

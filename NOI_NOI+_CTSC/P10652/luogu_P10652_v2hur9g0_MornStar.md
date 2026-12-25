### [P10652 [ROI 2017] 前往大都会 (Day 1)](https://www.luogu.com.cn/problem/P10652)

第一问是平凡的最短路。

第二问明示要把最短路图建出来，所以先建最短路图。

将 $dis_{to}=dis_u+w$ 的边保留下来即可。

然后是一条线路会被断开，这个时候需要将其拆成多条线路重新编号，因为这些断开的线路在之后已经没有关联了。

由于最短路图是 DAG，所以按 dis（或者拓扑序）排序可以去除后效性，对于在与 $i$ 同一线路上且 $dis_j<dis_i$ 的 $j$ 有转移方程 $dp_i=dp_j+(dis_i-dis_j)^2$，然后就是很套路的斜优了。

时间复杂度 $O(n\log n)$。

最后调了半个小时是因为没按 dis 排序，寄。

### code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using lb=long double;
const ll N=1e6+5,INF=0x3f3f3f3f3f3f3f3f;
struct edge{ll to,w,c;};
vector<edge>e[N];
vector<ll>dis;
vector<bool>vis;
struct node{
	ll now,dis;
	friend bool operator<(node x,node y){return x.dis>y.dis;}
};
priority_queue<node>q;
template<typename T>
void Dijkstra(int nc,int st,vector<edge>* g,vector<T>& dis){	
	dis.assign(nc+1,INF);
	vis.assign(nc+1,0);
	dis[st]=0;q.push({st,0});
	while(!q.empty()){
		int now=q.top().now;q.pop();
		if(vis[now])	continue;
		vis[now]=1;
		for(auto it:g[now]){
			if(dis[it.to]>dis[now]+it.w){
				dis[it.to]=dis[now]+it.w;
				q.push({it.to,dis[it.to]});
			}
		}
	}
}
struct LC_segment_tree{
	struct line{
		ll k,b;
		ll calc(ll x){return k*x+b;}
	}li[N];
	int cnt=0,siz=0,rt[N];
	struct segment_tree_node{int ls,rs,lazy;}t[N<<1];
	bool cmp(line a,line b,ll x){return a.calc(x)>b.calc(x);}
	void clear(){cnt=siz=0;}
	inline int new_node(){t[++siz]={0,0,0};	return siz;}
#define ls(p) t[p].ls
#define rs(p) t[p].rs
#define mid ((l+r)>>1)
	void change(int& p,int l,int r,int num){
		if(!p)	p=new_node();
		if(cmp(li[num],li[t[p].lazy],mid))	swap(num,t[p].lazy);
		if(cmp(li[num],li[t[p].lazy],l))	change(ls(p),l,mid,num);
		if(cmp(li[num],li[t[p].lazy],r))	change(rs(p),mid+1,r,num);
	}
	ll query(int p,int l,int r,int pos){
		if(!p)	return -INF;
		ll ret=li[t[p].lazy].calc(pos);
		if(l==r)	return ret;
		else{
			if(pos<=mid)	return max(ret,query(ls(p),l,mid,pos));
			else	return max(ret,query(rs(p),mid+1,r,pos));
		}
	}
	void add(ll k,ll b,vector<int>v){
		li[++cnt]={k,b};
		for(auto it:v)	change(rt[it],0,1e9,cnt);
	}
}T;
bool cmp(int x,int y){return dis[x]<dis[y];}
ll n,m,p[N],dp[N],c;
vector<int>in[N],num[N];
map<PII,bool>mp[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>m;T.li[0]={0,-INF};
	for(int i=1,k,lst;i<=m;i++){
		cin>>k>>lst;num[i].push_back(lst);
		for(int j=1,t,to;j<=k;j++)	cin>>t>>to,e[lst].push_back({to,t,i}),num[i].push_back(to),lst=to;
	}
	Dijkstra(n,1,e,dis);
	for(int i=1;i<=n;i++){
		for(auto it:e[i]){
			if(dis[i]+it.w==dis[it.to])	mp[it.c][{i,it.to}]=1;
		}
	}
	for(int i=1;i<=m;i++){
		for(int j=0,lst=-1;j<num[i].size();j++){
			if((j+1==(int)num[i].size()||!mp[i][{num[i][j],num[i][j+1]}])&&lst!=-1){
				c++;
				for(int k=lst;k<=j;k++)		in[num[i][k]].push_back(c);
				lst=-1;
			}else if(mp[i][{num[i][j],num[i][j+1]}]){
				if(lst==-1)	lst=j;
			}
		}
	}
	for(int i=1;i<=n;i++)	sort(in[i].begin(),in[i].end()),in[i].resize(unique(in[i].begin(),in[i].end())-in[i].begin());
	for(int i=1;i<=n;i++)	p[i]=i;sort(p+1,p+n+1,cmp);
	for(int i=1;i<=n;i++){
		for(auto it:in[p[i]])	dp[p[i]]=max(dp[p[i]],T.query(T.rt[it],0,1e9,dis[p[i]])+dis[p[i]]*dis[p[i]]);
		T.add(-2*dis[p[i]],dp[p[i]]+dis[p[i]]*dis[p[i]],in[p[i]]);
	}
	cout<<dis[n]<<" "<<dp[n]<<"\n";
}
```

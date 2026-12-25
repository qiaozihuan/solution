给一个 $2\log$ 做法。  
由于点权是只减不增的，可以二分。对于多个相同询问我们考虑整体二分，把询问划分到时间轴两边。  
在整体二分的单层中，我们要知道“时间 $\le mid$ 的修改在矩形内产生的总影响”，这是一个经典的离线扫描线问题。具体地，我们把询问拆成四个前缀和，把修改和询问都按照 $x$ 排序，然后用一个 BIT 维护即可。  
复杂度为 $O((\sum p+q)\log T \log m+nm)$ 。  

笔者实现得比较丑陋，建议自行编写代码（）
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=510,M=200010;
int n,m,q,T,s[N][N],ans[M],vis[M],lim[M];
struct node{int x,y,z,t;friend bool operator <(node a,node b){return a.x<b.x;}};vector<node> md;
struct event{int x,y,op,id;friend bool operator <(event a,event b){return a.x<b.x;}};vector<event> ed;
vector<int> d;
int t[M],loc[M];
void add(int p,int v){for(;p<=m+2;p+=p&-p) t[p]+=v;}
int qsum(int p){int r=0;for(;p;p-=p&-p) r+=t[p];return r;}
#define mid ((l+r)>>1)
void solve(int l,int r,vector<int> &d,vector<node> &md,vector<event> &ed){
  //d,md,ed 分别是询问编号，修改编号，和询问拆成的前缀和事件
	if(d.empty()) return;
	if(l==r){for(auto i:d) ans[i]=(l==T+1?-1:l-1);return;}
	int sz=d.size();
	for(int i=0;i<sz;i++) loc[d[i]]=i;
	vector<event> g=ed;
	for(auto& e:g) e.id=loc[e.id];
	vector<node> mdl,mdr;
	for(auto i:md) (i.t<=mid)?mdl.push_back(i):mdr.push_back(i);
	vector<int> sum(sz,0);int p=0;
	for(auto e:g){
		while(p<mdl.size()&&mdl[p].x<=e.x) add(mdl[p].y,mdl[p].z),p++;
		sum[e.id]+=qsum(e.y)*e.op;
	}
	for(int i=0;i<p;i++) add(mdl[i].y,-mdl[i].z);
	vector<int> qrl,qrr,isl(sz,0);
	for(int i=0;i<sz;i++){
		int id=d[i];
		if(sum[i]>lim[id]) qrl.push_back(id),isl[i]=1;
		else lim[id]-=sum[i],qrr.push_back(id);
	}
	vector<event> edl,edr;
	for(auto e:ed) isl[loc[e.id]]?edl.push_back(e):edr.push_back(e);
	solve(l,mid,qrl,mdl,edl);solve(mid+1,r,qrr,mdr,edr);
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>s[i][j],s[i][j]+=s[i-1][j]+s[i][j-1]-s[i-1][j-1];
	cin>>q;
	for(int i=1,x1,y1,x2,y2,w,S;i<=q;i++){
		cin>>x1>>y1>>x2>>y2>>w;S=s[x2][y2]-s[x1-1][y2]-s[x2][y1-1]+s[x1-1][y1-1];
		if(S<w) ans[i]=vis[i]=0;
		else{
			lim[i]=S-w;vis[i]=1;
			d.push_back(i);
			ed.push_back({x1-1,y1,   1,i});
			ed.push_back({x2,  y2+1, 1,i});
			ed.push_back({x1-1,y2+1,-1,i});
			ed.push_back({x2,  y1,  -1,i});
		}
	}
	cin>>T;
	for(int i=1,p;i<=T;i++){
		cin>>p;
		for(int j=1,x,y,z;j<=p;j++) cin>>x>>y>>z,md.push_back({x,y+1,z,i});
	}
	sort(md.begin(),md.end());sort(ed.begin(),ed.end());
	solve(1,T+1,d,md,ed);for(int i=1;i<=q;i++) cout<<ans[i]<<' ';
	return 0;
}
```

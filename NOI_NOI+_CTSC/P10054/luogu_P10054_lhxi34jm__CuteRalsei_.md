为啥是模拟赛 T4。其实感觉可以放 T1。

$A,B$ 表示两个公司服务的集合。 

考虑枚举第一个公司 $i$ 级，第二个 $j$ 级。要保证 $K$ 对。

显然 $i$ 增加时 $j$ 不增。

因此直接做是 $O(n)$。

我们考虑第一种情况：$A\cap B=\varnothing$。此时第一个使用并查集统计对数，第二个使用撤销并查集统计对数。

具体地，合并 $u,v$ 时，贡献为 $\displaystyle\binom{siz_u+siz_v}2-\binom{siz_u}2-\binom{siz_v}2$。

***

考虑 $A\cap B$ 不一定为空怎么做。

 对于 $u$ 维护二元组 $(rt_A(u),rt_B(u))$。表示在两个并查集根的二元组。用哈希记录二元组出现次数 $t$。

 那么需要去掉贡献 $\displaystyle\sum_{x,y}\binom{t(x,y)}2$。

 那么这个也是容易维护的，只需要支持插入删除即可。直接用启发式合并分裂暴力维护。

 复杂度一只 $\log$。

**不要用 `gp_hash_table`！另外修改 $rt$ 二元组不能使用并查集 $\operatorname{find}(x)$ 因为这样会多一个 $\log n$。应该直接维护 $root(x)$。**

```cpp
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
const int maxn=2e5+10;
long long gx,s;
unordered_map<unsigned long long,int> t;
#define calc(x) (1ll*(x)*((x)-1)/2)
unsigned long long Pair(pair<int,int> x){return 1ll*x.first<<31|x.second;}
void insert(pair<int,int> x){
	unsigned long long y=Pair(x);
	int &v=t[y];
	gx-=calc(v);
	++v;
	gx+=calc(v);
}
void erase(pair<int,int> x){
	unsigned long long y=Pair(x);
	auto it=t.find(y);
	int v=(*it).second;
	gx-=calc(v);
	--(*it).second;
	gx+=calc(v-1);
	if((*it).second==0)t.erase(y);
}
int f[2][maxn],siz[2][maxn],root[2][maxn];
vector<int> sub[2][maxn];
void init(int n){
	for(int i=1;i<=n;i++){
		for(int j=0;j<=1;j++)f[j][i]=i,siz[j][i]=1,sub[j][i]={i},root[j][i]=i;
		insert({i,i});
	}
}
int find(int rt,int x){
	if(f[rt][x]==x)return x;
	return find(rt,f[rt][x]);
}
stack<array<int,4>> op;
void merge(int rt,int x,int y){
	x=find(rt,x),y=find(rt,y);
	if(x==y&&rt)return op.push({12251225,12251225,12251225,12251225}),void();//push一些滚木
	else if(x==y)return;
	if(rt)op.push({x,y,siz[rt][x],siz[rt][y]});
	if(siz[rt][x]>siz[rt][y])swap(x,y);
	for(auto i:sub[rt][x]){
		erase({root[0][i],root[1][i]});
		root[rt][i]=y;
		insert({root[0][i],root[1][i]});
		sub[rt][y].push_back(i);
	}
	sub[rt][x].clear();
	f[rt][x]=y;
	s-=calc(siz[rt][x])+calc(siz[rt][y]);
	siz[rt][y]+=siz[rt][x];
	s+=calc(siz[rt][y]);
}
void split(){//rt=1
	auto [x,y,sx,sy]=op.top();
	op.pop();
	if(x==12251225&&y==12251225)return;
	f[1][x]=x,f[1][y]=y;
	s-=calc(sx+sy);s+=calc(sx)+calc(sy);
	siz[1][x]=sx,siz[1][y]=sy;
	if(siz[1][x]>siz[1][y])swap(x,y);
	sub[1][x].clear();
	int p=sub[1][y].size()-siz[1][x];
	for(int i=p;i<sub[1][y].size();i++){
		int z=sub[1][y][i];
		sub[1][x].push_back(z);
		erase({root[0][z],root[1][z]});
		root[1][z]=x;
		insert({root[0][z],root[1][z]});
	}
	sub[1][y].resize(p);
}
struct edge{
	int u,v;
};
unordered_map<int,vector<edge>> A,B;
set<int> levs;
void adda(int s){
	auto it=A.find(s);
	if(it==A.end())return;
	for(auto [u,v]:(*it).second)merge(0,u,v);
}
void addb(int s){
	auto it=B.find(s);
	if(it==B.end())return;
	for(auto [u,v]:(*it).second)merge(1,u,v);
}
void delv(int s){
	auto it=B.find(s);
	if(it==B.end())return;
	for(int i=1;i<=(*it).second.size();i++)split();
}
vector<int> lev;
signed main(){
	freopen("phoneplans.in","r",stdin);
	freopen("phoneplans.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int n,a,b;
	long long k;
	cin>>n>>a>>b>>k;
	if(k==0)return cout<<0,0;
	t.reserve(1<<23);A.reserve(1<<19);B.reserve(1<<19);
	init(n);
	levs.insert(0);
	for(int i=1;i<=a;i++){
		int u,v,l;
		cin>>u>>v>>l;
		A[l].push_back({u,v});
		levs.insert(l);
	}
	for(int i=1;i<=b;i++){
		int u,v,l;
		cin>>u>>v>>l;
		B[l].push_back({u,v});
		levs.insert(l);
	}
	int ans=INT_MAX;
	for(auto i:levs)lev.push_back(i);
	for(auto i:lev)addb(i);
	int l=0,r=lev.size()-1;
	for(;l<lev.size();l++){
		int L=lev[l];
		adda(L);
		while(r!=-1&&s-gx>=k){
			ans=min(ans,L+lev[r]);
			delv(lev[r]);
			r--;
		}
	}
	cout<<(ans==INT_MAX?-1:ans);
	return 0;
}

 ```

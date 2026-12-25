好多大力讨论和动态图连通性的题解，但为什么不无脑离线用可撤销并查集维护呢？~~才不是我不会前面的做法呢...~~

## 思路
前置知识：[P5787 二分图 /【模板】线段树分治](https://www.luogu.com.cn/problem/P5787) 切掉了这道题回来看这道差不多就是套板子的程度了。

考虑将操作离线下来后根据时间轴进行维护。具体地，你发现每条连线都会有时效性，我们随便离散化一下存储当前连线在哪段时间生效即可。特别地，样例也说明了会有一些连线直到询问结束依旧生效，我们需要额外进行一次遍历处理这些连线。

我们按时间轴建立线段树，将每条连线挂在它对应的区间上，类似地将询问挂在对应的点上。处理好后按照惯例遍历一次线段树即可。在进入当前区间时将连线并在一起，走到叶子结点就判断两点是否在一个并查集里，离开区间的时候再撤销即可。

可撤销并查集和线段树的时间复杂度均为 $O(\log n)$，故总时间复杂度为 $O(\log^2 n)$，可以通过本题。

## 代码
离线那段写的有点丑，将就看吧唉。
```cpp
#include<map>
#include<vector>
#include<iostream>
#include<unordered_map>
#define lc p<<1
#define rc p<<1|1
#define C 8281027
#define endl '\n'
#define fir first
#define sec second
#define mid (l+r)/2
using namespace std;
const int N=1e5+5;
struct H{
	int x,y,z;
}stk[N];
int n,m,tot,qlen,top,fas[N],siz[N];
unordered_map<int,int> id;
map<pair<int,int>,int> mo;
vector<pair<int,pair<int,int> > > as;
vector<int> num[N<<2],ask[N<<2];
pair<pair<int,int>,pair<int,int> > q[N];
void upd_road(int L,int R,int l,int r,int p,int k){
	if(L<=l&&r<=R) return void(num[p].push_back(k));
	if(L<=mid) upd_road(L,R,l,mid,lc,k);
	if(mid<R) upd_road(L,R,mid+1,r,rc,k);
}
void upd_ask(int a,int l,int r,int p,int k){
	if(l==r) return void(ask[p].push_back(k));
	if(a<=mid) upd_ask(a,l,mid,lc,k);
	else upd_ask(a,mid+1,r,rc,k);
}
int Findfa(int x){
	return (x==fas[x]?x:Findfa(fas[x]));
}
void HB(int x,int y){
	int fx=Findfa(x),fy=Findfa(y);
	if(fx==fy) return;
	if(fx>fy) swap(fx,fy);
	if(siz[fx]<siz[fy]) swap(fx,fy);
	fas[fy]=fx,siz[fx]+=siz[fy];
	stk[++top]={fx,fy,siz[fy]};
}
void work(int l,int r,int p,int now=top){
	for(auto a:num[p])
		HB(q[a].fir.fir,q[a].fir.sec);
	if(l==r){
		for(auto a:ask[p]){
			int x=as[a].sec.fir,y=as[a].sec.sec;
			int fx=Findfa(x),fy=Findfa(y);
			cout<<(fx==fy?"Y\n":"N\n");
		}
	}
	else work(l,mid,lc),work(mid+1,r,rc);
	while(now<top){
		H a=stk[top--];
		fas[a.y]=a.y,siz[a.x]-=a.z;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;string s;int a1,b1,a2,b2;
	for(int i=1;i<=2*n;i++) fas[i]=i,siz[i]=1;
	while(1){
		cin>>s;
		if(s[0]=='E') break;
		m++;cin>>a1>>b1>>a2>>b2;
		int x=a1*C+b1,y=a2*C+b2;
		if(!id[x]) id[x]=++tot;
		if(!id[y]) id[y]=++tot;
		x=id[x],y=id[y];
		if(s[0]=='O') if(!mo[{x,y}]) mo[{x,y}]=m;
		if(s[0]=='C') if(mo[{x,y}]) q[++qlen]={{x,y},{mo[{x,y}],m-1}},mo[{x,y}]=0;
		if(s[0]=='A') as.push_back({m,{x,y}});
	}
	for(auto x:mo){
		int a=x.second;if(!a) continue;
		q[++qlen]={x.first,{a,m}};
	}
	for(int i=1;i<=qlen;i++)
		upd_road(q[i].sec.fir,q[i].sec.sec,1,m,1,i);
	for(int i=0;i<as.size();i++)
		upd_ask(as[i].fir,1,m,1,i);
	work(1,m,1);
	return 0;
}
```

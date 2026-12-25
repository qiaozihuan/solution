一场模拟赛，只切了这一题，所以写一下题解。

不难发现如果一条船没有沉没，它在 $t$ 时刻的位置可以 $O(1)$ 确定。对于这种有若干个轨迹互不干扰的点，并且看情况是否对单点进行删除的问题，比如 [P5688](https://www.luogu.com.cn/article/i3u99efh)，一个很常见的做法是按照时间顺序从小到大，运用优先队列维护可能最早被删除的点。每次取出合法的队头将其删除，并且将新造成的可能最早被删除的点加进优先队列。重复这一操作，直到无法再删点为止。更深入地来讲，对于那些可能有关系的点，我们将它们放进若干集合中，使得同一个集合中的点互相有关系，不同集合中的点没有关系，一个点可能同时属于多个集合中。每次删点时，就在所有它存在的集合中将它删去，并且在这些集合中更新。

在这题中我们考虑什么样的船可能最快沉没。二维太麻烦了，所以先考虑一维的情况，即每条船只能往东走或者往西走。由于往东走、往西走都不会改变 $y$ 的大小，所以我们按照 $y$ 来分类。在同一类中，我们可以按照 $x$ 的大小来排序，对于两个不相邻的船，它们想要互相撞击而沉没，必然需要它们中间的船全部沉没，所以必然不可能是最早沉没的船。所以具体做法就是按照 $y$ 的值分类，将每类按照 $x$ 来排序，排完序后将相邻的船撞船的事件放进优先队列里，每一次弹出队头直到找到一个撞船双方都还没有沉没的事件，并且继续寻找与这个事件同时间的所有撞船事件，寻找完后把涉及到这些事件的所有船全部删除，并标记它们已经沉没，最后在它们所在的类中将它们删除，它们原本东边和西边最近的船变为了新的相邻船，所以加进优先队列里。重复这个操作，直到不再有撞船事件为止。每一类支持删除单点和动态排序，可以用 std::set 维护。

现在考虑二维的情况。我们需要对于每个方向的撞击都分个类，一共要在六个方面分类：$NS\to y_i,EW\to x_i,NE\to x_i-y_i,ES\to x_i+y_i,SW\to x_i-y_i,WN\to x_i+y_i$。分完类后，在每类中，除了 $EW$ 是按照 $y_i$ 从小到大排序之外，其它五类全部按照 $x_i$ 从小到大排序，并且扔进优先队列里的依然只有相邻的船。我们以 $NE$ 为例，将其中一类的船重新编号为 $1\sim m$，若船 $i<j$ 不相邻且会相撞，则 $d_i=E,d_j=N$，必然存在 $i\le k<j$ 使得 $d_k=E,d_{k+1}=N$，则船 $k$ 与 $k+1$ 更早相撞，所以不相邻的船必然不会扔进优先队列里。其他类同理。

假设船在 $d$ 维运动，一共有 $2d$ 个方向，撞击需要分 $2d^2-d$ 种类，每进行一次删除，在这 $2d^2-d$ 类船最多产生一个新的撞船事件，加进优先队列里，所以优先队列的进队次数最多 $O(d^2n)$ 次，时间复杂度 $O(d^2n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int _=2e5+5,inf=2e9;
int n,a[_],b[_],w[_],e[_];
char c[_];
map<int,set<pair<int,int> > >d[6];
struct P{
	int a,b,c;
	bool operator <(const P v)const{return a>v.a;}
};
priority_queue<P>q,qq;
inline int gft(int i,int x,int y){
	int t=0;
	if(c[i]=='N')t=b[i]-y;
	else if(c[i]=='S')t=y-b[i];
	else if(c[i]=='W')t=a[i]-x;
	else t=x-a[i];
	if(t<=0)return inf;
	else return t;
}
inline int get(int i,int j){
	if(c[i]==c[j])return inf;
	if(e[i]&&e[j]){
		if(a[i]!=a[j])return inf;
		else return max(gft(i,a[i],(b[i]+b[j])/2),gft(j,a[j],(b[i]+b[j])/2));
	}
	if(!e[i]&&!e[j]){
		if(b[i]!=b[j])return inf;
		else return max(gft(i,(a[i]+a[j])/2,b[i]),gft(j,(a[i]+a[j])/2,b[j]));
	}
	if(e[i]&&!e[j]){
		int x=gft(i,a[i],b[j]),y=gft(j,a[i],b[j]);
		if(x!=y)return inf;
		else return x;
	}
	if(!e[i]&&e[j]){
		int x=gft(i,a[j],b[i]),y=gft(j,a[j],b[i]);
		if(x!=y)return inf;
		else return x;
	}
}
inline void del(int i){
	w[i]=1;
	set<pair<int,int> >::iterator p,j,k;
	int x,y,X=(c[i]=='S')||(c[i]=='E'),Y=(c[i]=='S'||c[i]=='W');
	if(e[i]){
		p=d[0][a[i]].lower_bound({b[i],i});
		if(p!=d[0][a[i]].begin()){
			j=k=p;j--;k++;
			if(k!=d[0][a[i]].end())x=(*j).second,y=(*k).second,q.push({get(x,y),x,y});
		}
		d[0][a[i]].erase(p);
	}else{
		p=d[1][b[i]].lower_bound({a[i],i});
		if(p!=d[1][b[i]].begin()){
			j=k=p;j--;k++;
			if(k!=d[1][b[i]].end())x=(*j).second,y=(*k).second,q.push({get(x,y),x,y});
		}
		d[1][b[i]].erase(p);
	}
	p=d[2+X][a[i]+b[i]].lower_bound({a[i],i});
	if(p!=d[2+X][a[i]+b[i]].begin()){
		j=k=p;j--;k++;
		if(k!=d[2+X][a[i]+b[i]].end())x=(*j).second,y=(*k).second,q.push({get(x,y),x,y});
	}
	d[2+X][a[i]+b[i]].erase(p);
	p=d[4+Y][a[i]-b[i]].lower_bound({a[i],i});
	if(p!=d[4+Y][a[i]-b[i]].begin()){
		j=k=p;j--;k++;
		if(k!=d[4+Y][a[i]-b[i]].end())x=(*j).second,y=(*k).second,q.push({get(x,y),x,y});
	}
	d[4+Y][a[i]-b[i]].erase(p);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i]>>c[i];
		e[i]=(c[i]=='N'||c[i]=='S');
		if(e[i])d[0][a[i]].insert({b[i],i});
		if(!e[i])d[1][b[i]].insert({a[i],i});
		if(c[i]=='N'||c[i]=='W')d[2][a[i]+b[i]].insert({a[i],i});
		else d[3][a[i]+b[i]].insert({a[i],i});
		if(c[i]=='N'||c[i]=='E')d[4][a[i]-b[i]].insert({a[i],i});
		else d[5][a[i]-b[i]].insert({a[i],i});
	}
	for(int i=0;i<6;i++)
		for(auto j:d[i]){
			vector<int>v;
			for(auto k:j.second)v.push_back(k.second);
			for(int k=1;k<v.size();k++)q.push({get(v[k-1],v[k]),v[k-1],v[k]});
		}
	while(q.size()){
		set<int>t;
		P x=q.top();q.pop();
		if(x.a==inf)break;
		if(w[x.b]||w[x.c])continue;
		t.insert(x.b);t.insert(x.c);
		while(q.size()){
			P y=q.top();
			if(y.a!=x.a)break;
			q.pop();
			if(w[y.b]||w[y.c])continue;
			t.insert(y.b);t.insert(y.c);
		}
		for(auto i:t)del(i);
	}
	for(int i=1;i<=n;i++)
		if(!w[i])cout<<i<<'\n';
	return 0;
}
```

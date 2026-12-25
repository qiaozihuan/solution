提供一个无脑做法。

每次在原来路径上增加一个点。这样来寻找路径：找一个与原路径八联通且与目标点曼哈顿距离最近的点。然后走随机的几条曼哈顿路径。看看能否走到。

考虑增加一些后续的成功率。把与还没加进来的点八联通的点叫做危险点，我们钦定我们走的路径不能经过这些点。然后如果没找到就重新来过。不知为何就过了。

不理解的看代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
//#define int long long
void Init(){
}
const int inf=1e9;
struct Point{
	int x,y;
	bool operator !=(Point a){return x!=a.x||y!=a.y;}
	bool operator ==(Point a){return x==a.x&&y==a.y;}
};
int dist(Point x,Point y){return abs(x.x-y.x)+abs(x.y-y.y);}
struct solver{
	mt19937 g;
	string ans;
	unordered_map<int,int> used,edge,dan;
	unordered_map<int,Point> pre;
	Point now;
	int fx[4]={0,0,1,-1},fy[4]={1,-1,0,0};
	int get(int x,int y){return x*10005+y;}
	void add(Point p){
		int d=get(p.x,p.y);
		used[d]=1;
		for(int ox=-1;ox<=1;ox++){
			for(int oy=-1;oy<=1;oy++){
				int od=get(p.x+ox,p.y+oy);
				edge[od]=1;
			}
		}
		if(now!=p){
			if(now.x<p.x) ans+=">";
			else if(now.x>p.x) ans+="<";
			else if(now.y<p.y) ans+="^";
			else ans+="v";
		}
		now=p;
	}
	bool insert(Point pos){
		vector<Point> q;pre.clear();
		for(int k=0;k<4;k++){
			int d=get(now.x+fx[k],now.y+fy[k]);
			if(edge.count(d)&&!used.count(d)&&!dan.count(d)){
				q.push_back({now.x+fx[k],now.y+fy[k]});
				pre[d]=now;
			}
		}
		if(q.empty()) return 0;
		Point best=q[0];
		for(int i=0;i<(int)q.size();i++){
			Point cur=q[i];
			if(dist(cur,pos)<dist(best,pos)) best=cur;
			for(int k=0;k<4;k++){
				Point to={cur.x+fx[k],cur.y+fy[k]};
				int d=get(to.x,to.y);
				if(!pre.count(d)&&edge.count(d)&&!used.count(d)&&!dan.count(d)){
					q.push_back(to);
					pre[d]=cur;
				}
			}
		}
		vector<Point> c;
		for(Point p=best;p!=now;p=pre[get(p.x,p.y)])
			c.push_back(p);
		reverse(c.begin(),c.end());
		for(Point p:c) add(p);
		vector<int> moves(dist(best,pos),0);
		for(int i=0;i<abs(best.y-pos.y);i++) moves[i]=1;
		int sx=best.x<=pos.x?1:-1,sy=best.y<=pos.y?1:-1;
		for(int ooo=1;ooo<=10;ooo++){
			shuffle(moves.begin(),moves.end(),g);
			Point p=best;
			bool flag=1;
			c.clear();
			for(int o:moves){
				if(!o) p.x+=sx;
				else p.y+=sy;
				int d=get(p.x,p.y);
				if(used.count(d)||dan.count(d)){
					flag=0;
					break;
				}
				c.push_back(p);
			}
			if(!flag) continue;
			for(Point p:c) add(p);
			return 1;
		}
		return 0;
	}
	bool solve(vector<Point> vec,unsigned int seed){
		g.seed(seed);used.clear();edge.clear();
		ans="";
		now={0,0};
		add(now);
		for(int i=0;i<(int)vec.size();i++){
			dan.clear();
			for(int j=i+1;j<(int)vec.size();j++)
				for(int ox=-1;ox<=1;ox++)
					for(int oy=-1;oy<=1;oy++)
						dan[get(vec[j].x+ox,vec[j].y+oy)]=1;
			if(!insert(vec[i])||ans.size()>2000000)
				return 0;;
		}
		return 1;
	}
}s;
void Solve(){
	int n;
	cin>>n;
	vector<Point> a(n);
	for(Point &o: a) cin>>o.x>>o.y;
	mt19937 g(time(0));
	while(1){
		if(s.solve(a,g())){
			cout<<s.ans<<endl;
			return;
		}
	}
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int T=1;Init();
//	cin>>T;
	while(T--) Solve();
	return 0;
}
```

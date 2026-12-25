很牛的一道题目。

根据 $x^2$ 的凸性，可能成为答案的向量一定在其所处组的凸包上面。对于多个向量加法，那对应的就是 Minkowski 和了。于是对于每一组向量建立凸包，把对于所有向量进行 Minkowski 和，然后遍历最后的凸包寻找最优答案即可。

如果没有想到第一步凸包怎么办？我们可以从第二步那里反向推回去，没反应出第一步的凸包，但是看到向量的总和我们肯定会想到 Minkowski 和，然而这个时候我们会想到为了尽可能远离起点，所以这个点必须处于“最外面一层”，也就是 Minkowski 和之后的凸包上的点才是有用的点，所以我们需要对于每一组单独建立凸包然后进行 Minkowski 和。

如果快速对于多组向量求解 Minkowski 和？直接一个一个合并复杂度是错的，因为单次的时间复杂度是 $O(|A|+|B|)$。一般对于这种复杂度的处理就是你按照 $|A|$ 的大小从小往大一个一个合并就对了！参考 [CF150E Freezing with Style](https://www.luogu.com.cn/problem/CF150E) 也是这种处理方法，和启发式合并很像。当然我们也可以分治求。

这里有一种更为高妙的方法，和两个凸包求 Minkowski 和一样，我们只要对于所有凸包中的所有边都放在一起然后极角排序一下放入新的凸包就行了。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=3e5+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
struct Point{
	int x,y;
	bool operator < (const Point &rhs) const { return x<rhs.x||(x==rhs.x&&y<rhs.y); }
}; typedef Point Vector; vector<Point> s[maxn],t;
ll Cross (Vector v1,Vector v2){ return 1ll*v1.x*v2.y-1ll*v1.y*v2.x; }
struct node{
	Point P; int id,x;
	bool operator < (const node &rhs) const { return Cross(P,rhs.P)<=0; }
};
Vector operator + (Vector v1,Vector v2){ return (Vector){v1.x+v2.x,v1.y+v2.y}; }
Vector operator - (Vector v1,Vector v2){ return (Vector){v1.x-v2.x,v1.y-v2.y}; }
int n; ll ans=0; vector<Point> H;
priority_queue<node> q;
vector<Point> Hull(vector<Point> S){
	int sz=S.size(); if(sz<=1) return S;
	sort(S.begin(),S.end()); int k=0,t; 
	H.clear(); H.resize(2*sz); 
	for(int i=0;i<sz;H[k++]=S[i++])
		while(k>1&&Cross(S[i]-H[k-1],H[k-1]-H[k-2])>=0) k--;
	for(int i=sz-2,t=k;i>=0;H[k++]=S[i--])
		while(k>t&&Cross(S[i]-H[k-1],H[k-1]-H[k-2])>=0) k--;
	H.resize(k-1); return H;
}
vector<Point> Minkowski(){
	H.clear();
	for(int i=1;i<=n;i++){
		Point P=s[i][0];
		for(int j=0;j+1<s[i].size();j++) s[i][j]=s[i][j+1]-s[i][j];
		s[i].back()=P-s[i].back();
		if(i==1) H.pb(P);
		else H.front()=H.front()+P;
		q.push((node){s[i][0],i,0});
	}
	while(q.size()){
		node z=q.top(); q.pop();
		H.pb(H.back()+z.P); 
		if(z.x+1<s[z.id].size()) q.push((node){s[z.id][z.x+1],z.id,z.x+1});
	}
	return H;
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		int m,x,y; cin>>m;
		for(int j=1;j<=m;j++){
			cin>>x>>y;
			s[i].pb((Point){x,y});
		}
		s[i]=Hull(s[i]);
	}
	t=Minkowski(); t=Hull(t);
	for(auto t:H) ans=max(ans,1ll*t.x*t.x+1ll*t.y*t.y);
	cout<<ans;
	return 0;
}
```

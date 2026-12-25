手玩一下样例，图论模型比较清晰，是个染色问题，建图就是一对不能穿同色球衣的球员连一条边。

由于每条边都只连接上下两行和本行中的最近右侧点，简单画图验证可知没有两条边相交，故构造的图为平面图。由四色定理（任意平面图的色数至多为 4）可知，答案只可能在 1 到 4 之间。

以下为分类讨论。

### 1. 答案为 1

这个图中不能有边，否则至少需要 2 种颜色。

### 2. 答案为 2

易知这个图是一个二分图，跑一遍 DFS 或 BFS 判断。

### 3. 答案为 3

这是较为复杂的一种情况。

分析我们得到的这个图的性质：

第一，内部面都是三角形：任意三个相邻的顶点（例如一个点与它右侧同行最近点、右侧上一行最近点、右侧下一行最近点）会形成一个三角形面。

第二，外部面是一个多边形，由最外层的点组成。

定义“内部顶点”为同时满足以下条件的点：同行左侧存在最近邻，同行右侧存在最近邻，上一行右侧存在最近邻，下一行右侧存在最近邻。

考虑一个内部顶点 $v$。由于所有内部面都是三角形，记围绕 $v$ 的 $n$ 个相邻顶点和其本身形成的子图为 $W_n$。

子图 $W_n$ 由一个中心顶点 $v$ 和一个 $n$ 边形环组成，中心与环上所有顶点相连。在这里，$n$ 就是 $v$ 的度数（即与 $v$ 相连的边数）。

如果 $n$ 是偶数：环上顶点可以用两种颜色交替染色，中心用第三种颜色，答案为 3。

如果 $n$ 是奇数：环上顶点无法用两种颜色交替染色（因为奇数环不是二分图），必须使用第三种颜色，中心顶点无法找到与所有邻居都不同的颜色，因此需要第 4 种颜色。

因此，每个内部顶点的度数必须是偶数，否则整个图无法用三种颜色染色。

至于外部顶点，我们可以从外部面向内逐步染色：先给外部面边界上的顶点染色（外部面是一个多边形，用 3 种颜色），然后向内部扩展。每遇到一个内部顶点，由于它的度数是偶数，它的邻居已经用了两种颜色交替，中心可以用第三种颜色，不会冲突。

如果所有内部顶点的度数都是偶数，那么这种从外向内的染色过程总能成功。反之，只要存在一个内部顶点度数为奇数，围绕它的子图就需要 4 色，整个图也就需要 4 色。

### 4. 答案为 4

不满足以上三种中的任意一种情况，则答案为 4。

按照上面所说的过程实现，即可得到 AC 代码。

# AC code

```
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10;
const int M=31;
int T,n,lst[N],col[N];bool g[N][N];
vector<int> vec[N]; 
struct node{
	int x,y;
}a[N];
bool cmp(node a,node b){
	return a.x<b.x;
}
bool check2(){
	for(int i=1;i<=n;i++){
		if(col[i]!=-1) continue ;
		queue<int> q;
		q.push(i);col[i]=1;
		while(!q.empty()){
			int x=q.front();q.pop();
			for(auto y:vec[x]){
				if(col[y]==-1){
					col[y]=3-col[x];
					q.push(y);
				}
				else if(col[y]==col[x]) return 0;
			}
		}
	}
	return 1;
}
int solve(){
	cin>>n;
	memset(g,0,sizeof(g));
	memset(lst,-1,sizeof(lst));
	memset(col,-1,sizeof(col));
	for(int i=1;i<=n;i++) vec[i].clear();
	for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].y;
	sort(a+1,a+n+1,cmp);
	bool flag=0;
	for(int i=n;i>=1;i--){
		for(int r=a[i].y-1;r<=a[i].y+1;r++){
			if(r<1||r>M-1||lst[r]==-1) continue ;
			g[i][lst[r]]=g[lst[r]][i]=1;flag=1;
		}
		lst[a[i].y]=i;
	}
	if(!flag) return 1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(g[i][j]) vec[i].push_back(j);
		}
	}
	if(check2()) return 2;
	vector<int> row[M];
	for(int i=1;i<=n;i++) row[a[i].y].push_back(i);
	for(int i=1;i<=n;i++){
		int l=-1,r=-1;
		for(auto j:row[a[i].y]){
			if(a[j].x<a[i].x) l=j;
			else if(a[j].x>a[i].x){
				r=j;break ;
			}
		}
		if(l==-1||r==-1) continue ;
		int up=-1,down=-1;
		if(a[i].y-1>=1){
			for(auto j:row[a[i].y-1]){
				if(a[j].x>a[i].x){
					up=j;break ;
				}
			}
		}
		if(up==-1) continue ;
		if(a[i].y+1<=M-1){
			for(auto j:row[a[i].y+1]){
				if(a[j].x>a[i].x){
					down=j;break ;
				}
			}
		}
		if(down==-1) continue ;
		int cnt=0;
		if(a[i].y-1>=1){
			for(int j:row[a[i].y-1]){
				if(a[j].x>a[l].x&&a[j].x<a[i].x) cnt++;
			}
		}
		if(a[i].y+1<=M-1){
			for(auto j:row[a[i].y+1]){
				if(a[j].x>a[l].x&&a[j].x<a[i].x) cnt++;
			}
		}
		if(cnt&1) return 4;
	} 
	return 3;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>T;
	for(int i=1;i<=T;i++) cout<<"Case #"<<i<<": "<<solve()<<"\n";
	return 0;
}

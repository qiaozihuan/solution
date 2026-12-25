## 题目大意
给定一张 $n \times n$ 的网格，其中有 $p$ 个笼子，每个笼子对应一只动物。每只动物有一个速度，并会给出某个时间点时该动物的位置。需要求出一种可能的对应关系：每只动物属于哪个笼子。

## 思考分析
根据题意，某只动物无论身在何处，都必须在最早被观测到的时刻 $t$ 到达点 $(x_t, y_t)$。因此我们只需要记录每只动物最早被观测到的时间与位置即可。

由常识可知，若某只动物的速度为 $v$，则它可以在 $[0, v]$ 中任意选择一个整数作为某一时刻的实际速度。因此我们可以让这只动物以最大速度移动到某个笼子，然后原地不动，这样就能判断该动物能否到达该笼子。

## 算法选择
数据范围 $1 \leq n, p \leq 100$，$x, y \leq n$，适合采用 BFS 预处理距离，再通过 DFS 进行匹配。匹配时采用贪心策略，优先处理可选笼子数量最少的动物，以降低搜索复杂度。

## 复杂度分析
对每个笼子执行一次 BFS，时间复杂度为 $O(p \cdot n^2)$。

每只动物最多与 $p$ 个笼子进行匹配检查，总检查次数为 $O(p^2)$。

总时间复杂度约为 $O(p \cdot n^2)$，在给定数据范围内可以接受。
## 代码区
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=110,inf=0x3f3f3f3f;
const int dx[4]={0,0,-1,1},dy[4]={1,-1,0,0};//表示上下左右四个方向 
struct DW{//存储动物信息的结构体 
	int v;//动物的速度 
	int t,x,y;//动物最早被看到的时间、坐标 
	int po;//动物最开始的编号（中途会被打乱） 
	int ans[N],al;//这只动物可以匹配的笼子以及数量 
	int cl;//最终匹配的答案 
}dw[N];
struct LZ{//存储笼子信息的结构体 
	int x,y,use;//坐标以及使用情况 
}lz[N];
int n,p,r;
int mp[N][N];//地图：1有障碍物，0无障碍物 
int a[N][N];//bfs用于存储每个点到笼子的最短距离 
inline bool cmpdw(const DW&x,const DW&y){return x.al<y.al;}
//贪心（剪枝）：从可匹配笼子数量最少的动物开始dfs 
inline bool cmpou(const DW&x,const DW&y){return x.po<y.po;}
//输出按原始编号排序 
inline void bfs(int pos){
//用于计算从第pos个笼子出发，到地图上没有障碍物点的距离
//套用模板…… 
	queue<pair<int,int> >q;
	memset(a,inf,sizeof a);
	int sx=lz[pos].x,sy=lz[pos].y;
	a[sx][sy]=0;q.push({sx,sy});
	while(!q.empty()){
		int fx=q.front().first,fy=q.front().second;
		q.pop();
		for(int i=0,tx,ty;i<4;++i){
			tx=fx+dx[i],ty=fy+dy[i];//方向偏移 
			if(tx>=1&&ty>=1&&tx<=n&&ty<=n&&mp[tx][ty]==0&&a[tx][ty]>a[fx][fy]+1)
				q.push({tx,ty}),a[tx][ty]=a[fx][fy]+1;
		}
	}
	return;
}
inline void dfs(int x){
//用于获取动物最后匹配笼子的答案 
	if(x==p+1){
		sort(dw+1,dw+p+1,cmpou);
		//按原始动物编号排序 
		for(int i=1;i<=p;++i)
			cout<<i<<" "<<lz[dw[i].cl].x<<" "<<lz[dw[i].cl].y<<"\n";
		exit(0);//题目：找到一组解便可以退出 
	}
	for(int i=1;i<=dw[x].al;++i)//遍历可以匹配的笼子 
		if(lz[dw[x].ans[i]].use==0){//如果未被使用 
			lz[dw[x].ans[i]].use=1;//标记使用情况 
			dw[x].cl=dw[x].ans[i];//标记答案 
			dfs(x+1);//进入下一层 
			lz[dw[x].ans[i]].use=0;
		}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=n;++j){
			char c;cin>>c;
			if(c=='*')mp[i][j]=1;//障碍物 
			else mp[i][j]=0;//空地 
		}
	cin>>p;
	for(int i=1;i<=p&&cin>>lz[i].x>>lz[i].y;++i)
		lz[i].use=0;//初始化：笼子未被使用 
	for(int i=1;i<=p&&cin>>dw[i].v;++i)
		dw[i].al=0,dw[i].t=INT_MAX,dw[i].po=i;
		//将匹配笼子数量设为0
		//为了查找最早出现的地方，将时间设为inf（极大值） 
		//记录原始编号 
	cin>>r;
	for(int t,x,y,j,i=1;i<=r&&cin>>t>>x>>y>>j;++i)
		if(dw[j].t>t)dw[j].t=t,dw[j].x=x,dw[j].y=y;
		//保留最早的一条观测记录 
	for(int i=1;i<=p;++i){//遍历笼子对于图上各点的最小距离 
		if(i==1||lz[i].x!=lz[i-1].x||lz[i].y!=lz[i-1].y)bfs(i);
		//如果是同一个笼子就找一次就够了！ 
		for(int j=1;j<=p;++j){//遍历所有动物 
			int x=dw[j].x,y=dw[j].y,t=dw[j].t,v=dw[j].v;//观测到的时间、坐标、以及动物的速度 
			int dis=a[x][y],s=v*t;//到笼子最短距离以及可以跑的最长距离 
			if(s>=dis)dw[j].ans[++dw[j].al]=i;//如果到得了，将笼子编号加入可选的列表中 
		}
	}
	sort(dw+1,dw+p+1,cmpdw);//贪心优化：选择笼子匹配数少的先分配 
	dfs(1);//查找答案 
	//保证题目有解，不用输出其他的东西 
	return 0;
}
//时间复杂度约为O(p*n^2) 
```

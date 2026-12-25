题意略。

发现对于一次的正方形覆盖来说，必然是挨着上一次覆盖以后能经过的点的。

所以我们通过上一次覆盖的点先列后行地拓展矩形，枚举矩形覆盖次数，对每次矩形覆盖打上时间戳。

很显然按这样子拓展，每次覆盖完的正方形必然是与起点联通的，故最终答案就是结束位置的时间戳。

由于每个点只会被覆盖一次，均摊下来 $O(rc)$ 的。

```cpp
#include<bits/stdc++.h>
#define mi make_pair
#define pii pair<int,int>
//#define debug
using namespace std;

const int N=6e6+10,inf=0x3f3f3f3f;
int ffy[N],fyf[N];
pii fyy[N];
int d[4][2]={{0,1},{0,-1},{-1,0},{1,0}};
int *a[N];
char op[N];
int r,c,n;
int *id[N];
pii *dp[N];
struct node{
	int x,y,v;
	int id;
	inline friend bool operator<(node a,node b){
		return a.v<b.v;
	}
	inline friend bool operator>(node a,node b){
		return a.v>b.v;
	}
};

inline bool check(int x,int y){
	return x>0&&x<=r&&y>0&&y<=c;
}

int ans;
inline void bfs(pair<int,int>be,pair<int,int>ed){
	vector<pair<int,int> > q[3];
	for(int i=1;i<=r;++i)	
		for(int j=1;j<=c;++j) dp[i][j]=mi(inf,inf);//第一维存的是时间戳，第几次覆盖 第二维存的是拓展了几行、几列 
	dp[be.first][be.second]=mi(0,n);//表示第 0 个矩形，已经拓展了 n 行 
	q[0].emplace_back(be.first,be.second);
	int nowdis=0;
	while(!q[0].empty()){//最外面套的枚举正方形覆盖次数 
		int nxtdis=nowdis+1;
		#ifdef debug
			cout<<nxtdis<<":::"<<endl;
		#endif
		for(int i=0,x,y;i<(int)q[0].size();++i){//拓展出当前能走的所有点 
			x=q[0][i].first,y=q[0][i].second;
			pii ndis=dp[x][y];
			for(int j=0,tx,ty;j<4;++j)
				if(check(tx=x+d[j][0],ty=y+d[j][1])&&dp[tx][ty]==mi(inf,inf)&&!a[tx][ty])
					q[0].emplace_back(tx,ty),dp[tx][ty]=ndis;
			#ifdef debug
				cout<<"1       "<<x<<' '<<y<<' '<<ndis.first<<' '<<ndis.second<<endl;
			#endif
		}
		for(pii i:q[0]) q[1].push_back(i);
		for(int i=0,x,y;i<(int)q[1].size();++i){ //优先拓展列，宽度 
			x=q[1][i].first,y=q[1][i].second;
			pii ndis=dp[x][y];
			for(int j=0,tx,ty;j<2;++j)
				if(check(tx=x+d[j][0],ty=y+d[j][1])&&dp[tx][ty]==mi(inf,inf)){
					if(ndis.first==nowdis)	dp[tx][ty]=mi(nxtdis,1); //新开的矩形，当前宽度为 1
					else if(ndis.second+1<=n) dp[tx][ty]=mi(nxtdis,ndis.second+1); //已有矩形拓展宽度
					else continue;
					q[1].emplace_back(tx,ty);
				}
			#ifdef debug
				cout<<"2       "<<x<<' '<<y<<' '<<ndis.first<<' '<<ndis.second<<endl;
			#endif
		}
		for(pii i:q[1]) q[2].push_back(i);
		for(int i=0,x,y;i<(int)q[2].size();++i){//接着拓展行，长度 
			x=q[2][i].first,y=q[2][i].second;
			pii ndis=dp[x][y];
			for(int j=2,tx,ty;j<4;++j)
				if(check(tx=x+d[j][0],ty=y+d[j][1])&&dp[tx][ty]==mi(inf,inf)){
					if(ndis.first==nowdis) dp[tx][ty]=mi(nxtdis,n+1); //新开矩形，长度为 1
					else if(ndis.first==nxtdis && ndis.second<n && n+1<=(n<<1)) dp[tx][ty]=mi(nxtdis,n+1); //如果宽度没有跑满 n，与新开没什么区别
					else if(ndis.first==nxtdis && ndis.second==n && n+2<=(n<<1)) dp[tx][ty]=mi(nxtdis,n+2);//跑满 n，说明原来的算在新矩形内，也要算上一行
					else if(ndis.first==nxtdis && ndis.second>n && ndis.second+1<=(n<<1)) dp[tx][ty]=mi(nxtdis,ndis.second+1); //拓展新行  
					else continue;
					q[2].emplace_back(tx,ty);
				}
			#ifdef debug
				cout<<"3       "<<x<<' '<<y<<' '<<ndis.first<<' '<<ndis.second<<endl;
			#endif	
		}
		q[0].clear();
		for(pii i:q[2]) (dp[i.first][i.second].first==nxtdis)&&(q[0].push_back(i),1);
		q[1].clear();q[2].clear();
		nowdis=nxtdis;
	}
	printf("%d\n",dp[ed.first][ed.second].first); 
}

signed main(){
	scanf("%d%d%d",&r,&c,&n);
	pair<int,int>be,ed;
	scanf("%d%d",&be.first,&be.second);
	scanf("%d%d",&ed.first,&ed.second);
	for(int i=1;i<=r;++i){
		a[i]=ffy+(i-1)*c+1;
		dp[i]=fyy+(i-1)*c+1;
		id[i]=fyf+(i-1)*c+1;
		scanf("%s",op+1);
		for(int j=1;j<=c;++j) a[i][j]=(op[j]=='#');
	}
	bfs(be,ed);
	return(0-0);
}
```

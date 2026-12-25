赛时一度认为是不可做题，赛后仔细思考了一下会了，虽然确实含有一定的脑电波成分。

首先你发现这个限制很多，并且数据范围很小，然后这个点的状态也没有确定，但是状态只有两种。并且收益是绑定点的状态的，自然而然的想到拆点，然后就想到了网络流这一块的东西。

接下来是一些我脑电波后想到的东西。

令 $a_P=(x_P+y_P+z_P)\bmod 2$，$b_P=a_P\oplus c_P$。

首先我们知道对于两个数字 $x$ 和 $y$，有：

$$\begin{aligned} (x-y)^2\equiv x-y\pmod 2\end{aligned}$$

于是那个空间距离代入上式可得：

$$\begin{aligned} (x_P-x_Q)^2\equiv x_P-x_Q\pmod 2\end{aligned}$$

$$\begin{aligned} (y_P-y_Q)^2\equiv y_P-y_Q\pmod 2\end{aligned}$$

$$\begin{aligned} (z_P-z_Q)^2\equiv z_P-z_Q\pmod 2\end{aligned}$$

三个式子相加可得：

$$\begin{aligned} (x_P+y_P+z_P)\equiv (x_Q+y_Q+z_Q)\pmod 2\end{aligned}$$

故对于平方距离为 $D$ 的两个点，坐标和奇偶性刚好为 $D\bmod 2$。

于是你发现这个限制：

$$\begin{aligned} c_P+c_Q+D\equiv 0\pmod 2\end{aligned}$$

实际上等价于：

$$\begin{aligned} b_P=b_Q\end{aligned}$$

令 $Siz_{D,P}$ 表示到点 $P$ 距离为 $D$ 的点的集合。
所以想要获得那个矩阵给的能量，所有 $Q\in Siz_{D,P}$ 的 $b$ 要么全 $1$ 要么全 $0$。

由于只能每个点的 $c$ 只能有一种状态，考虑最小割。

每个点 $P$ 对应一个节点，然后我们令割后源侧表示 $b_P=0$，汇侧表示 $b_P=1$。

然后你发现这个东西如果拆点建完图以后答案相当于总的收益减去最小割。

新建源汇点 $S$ 和 $T$，令 $w_1=A_{0,a_p,P}$，$w_2=A_{0,1-a_p,P}$，这个 $A$ 就是给出来的那个矩阵。然后对于每个点 $P$：

+ 连边 $(S,P,w_1)$，$(P,T,w_2)$。

+ 对于 $D\in[1,3]$，$Q\in Siz_{D,P}$，新建辅助节点 $X$ 和 $Y$，意义参考上面的源汇测，分别连边 $(S,X,w1)$，$(X,Q,inf)$，$(Q,Y,inf)$，$(Y,T,w2)$。

然后你就把图建完了，跑一遍最大流即可。

默认图的边数量级为 $O(n)$，时间复杂度 $O(n^3)$，$n$ 为点的个数。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=110,inf=1e17;
int a[4][2][N][N][N],n,m,h,tot=0,ans=0;
inline int sqr(int x){
	return x*x;
}
inline int dis(int x,int y,int z,int X,int Y,int Z){
	return sqr(x-X)+sqr(y-Y)+sqr(z-Z);
}
struct node{
	int x,y,z;
}p[N*N]; 
int s[N*N],t[N*N];//s[i]=(x+y+z)%2 t[i]=c[i]^s[i]
int S,T; 
struct edge{
	int v,w,nxt;
}e[N*N*N];
int cnt=1,head[N*N*N];
inline void add(int u,int v,int w){
//	cout<<u<<" "<<v<<" "<<w<<"\n";
	e[++cnt]={v,w,head[u]};
	head[u]=cnt;
	e[++cnt]={u,0,head[v]};
	head[v]=cnt;
}
int dep[N*N],now[N*N];
bool vis[N*N];
bool bfs(){
	queue<int> q;
	for(int i=1;i<=T;i++){
		dep[i]=inf;now[i]=0;
		vis[i]=0;
	}
	now[S]=head[S];
	dep[S]=0;
	q.push(S);
	while(q.size()){
		int u=q.front();
//		cout<<"u="<<u<<"\n";
		q.pop();
		vis[u]=0;
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].v,w=e[i].w;
			if(w<=0)continue;
			if(dep[v]==inf){
				dep[v]=dep[u]+1;
				now[v]=head[v];
				if(v==T)return true;
				if(!vis[v])vis[v]=1,q.push(v);
			}
		}
	}
	return false;
}
int dfs(int u,int sum){
	if(u==T)return sum;
	int f=0,k=0;
	for(int i=now[u];i;i=e[i].nxt){
		now[u]=i;
		int v=e[i].v,w=e[i].w;
		if(w<=0)continue;
		if(dep[v]!=dep[u]+1)continue;
		k=dfs(v,min(sum,w));
		if(k==0)dep[v]=inf;
		e[i].w-=k;e[i^1].w+=k;
		f+=k;sum-=k;
	}
	return f;
}
int dinic(){
	int res=0;
	while(bfs()){
		res+=dfs(S,inf);
	//	cout<<"OK_here\n";
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>h;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int k=1;k<=h;k++){
				p[++tot]={i,j,k};
				s[tot]=(i+j+k)%2;
			}
		}
	}
	S=7*n*m*h+1;
	T=S+1;
	for(int D=0;D<=3;D++){
		for(int c=0;c<=1;c++){
			for(int i=1;i<=n;i++){
				for(int j=1;j<=m;j++){
					for(int k=1;k<=h;k++){
						cin>>a[D][c][i][j][k];
					}
				}
			}			
		}
	}
	int P=tot;
	for(int i=1;i<=tot;i++){
		int x=p[i].x,y=p[i].y,z=p[i].z;
		add(S,i,a[0][s[i]][x][y][z]);
		add(i,T,a[0][1-s[i]][x][y][z]);
		ans+=(a[0][s[i]][x][y][z]);
		ans+=a[0][1-s[i]][x][y][z];
		int r1=0,r2=0;
		for(int D=1;D<=3;D++){
			r1=a[D][s[i]][x][y][z];r2=a[D][1-s[i]][x][y][z];
			ans+=(r1+r2);
			add(S,P+1,r1);
			add(P+2,T,r2);
			add(P+1,i,inf);
			add(i,P+2,inf);
			for(int j=1;j<=tot;j++){
				if(i==j)continue;
				if(dis(p[i].x,p[i].y,p[i].z,p[j].x,p[j].y,p[j].z)==D){	
					add(P+1,j,inf);
					add(j,P+2,inf);
				}
			}
			P+=2;
		}
	}
//	cout<<"S="<<S<<" T="<<T<<" P="<<P<<" tot="<<tot<<"\n";
	cout<<ans-dinic()<<"\n";
	return 0;
}
/*2 2 2
1 1
1 1

1 1
1 1

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0

10 10
10 10

10 10
10 10

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0

0 0
0 0*/
```

::::

赛时主播写完了四个题之后尝试写这个题，然后发现不会以后尝试甩给队友，被队友怒喷你不是队长吗怎么把难题甩给我做。

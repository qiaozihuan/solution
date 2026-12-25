# Part 1：前言

由于唯一的题解写的太过简略，因此补一个有详细证明和过程的题解 QAQ。

# Part 2：正文

考虑将原图转化为一个 $n\times m$ 的点阵，然后把每一个积木看成连接两个点的一条边。考虑发掘这个图的一些性质。

- 图上有且仅有一个点度数为零，且度数不为零的点度数全为 $1$。

  这一点根据定义容易证明。下文中我们记这个度数为 $0$ 的点为 $s$。

- 在图中做一次操作相当于从 $s$ 周围四个点中选一个点 $v$，将其本来连向 $w$ 的边断掉，并向 $s$ 连边。同时 $w$ 将成为新的 $s$。

  经过简单观察可以得出上述结论。

现在问题变为了，我们可以做若干次上述操作，然后将当前局面的图（记为 $G_s$）转化为给定局面的图（记为 $G_t$)。

但是到这里还是没有什么思路。我们尝试将操作进一步分割。具体而言，我们将其拆分为 $s$ 向 $v$ 连边和 $v$ 向 $w$ 断边两步。我们不妨将空位看成一个棋子，那么这个过程相当于是棋子从 $s$ 走向 $v$，改变边 $(s,v)$ 的存在状态，从 $v$ 走向 $w$，改变边 $(v,w)$ 的存在状态。

那么我们不妨把删边断边变成改变每个边的属性，这个属性为 $0$ 当且仅当边不存在，反之依然。初始时，每个点和其周围的四联通点都有连边，但一部分边状态为 $0$，另一部分状态为 $1$。我们可以使用棋子走过一些点来取反一些边，**但是走的路径要求是按照 $0101\cdots01$ 的顺序排列**，我们的目标是让生成的图 $G_s$ 和 $G_t$ 相同。

首先考虑后者。取反使得数字相同的经典套路是异或。我们考虑构建一个新的叠加图 $G_d$。其中 $G_d$ 中每条边的状态是 $G_s$ 和 $G_t$ 对应位置的边的状态的异或。我们现在的目标是让图 $G_d$ 每条边的状态全为 $0$。

考虑先发掘一下图 $G_d$ 的性质。

- 令在图 $G_s$ 中度数为零的点为 $s$，$G_t$ 中为 $t$。则在图 $G_d$ 中除 $s,t$ 以外，所有点的周围相连的状态为 $1$ 的边的条数（下文简称为度数）是零或二。

  注意到在 $G_s$ 和 $G_t$ 中，除去 $s$ 和 $t$，每个点度数均为一。那么其边权异或叠加后每个点度数只能为零或二。这一点比较显然。

  同时我们可以注意到，图中不存在度数为一的点当且仅当 $s=t$。

- 如果只保留状态为 $1$ 的边，图 $G_d$ 由若干个环或一条以 $s,t$ 为两端点的链和若干个环构成。

  去掉所有度数为零的点，由于每个点度数为二且至多两个点度数为一，所以一定由若干环构成或一条链加上若干环。而链的端点度数一定为一，所以链的端点一定为 $s$ 或 $t$。

不妨先考虑存在链的情况。我们考察从 $s$ 到 $t$ 的这条链。注意到如果我们把这条路径拉出来拍到 $G_s$ 上，$G_s$ 上的边一定满足其状态呈现 $0101\cdots01$ 交替的状态。

为什么？我们通过一些引理来说明这些事情。下文令这条路径为 $s\rightarrow u_1\rightarrow u_2\rightsquigarrow u_l\rightarrow t$。

- $(s,u_1)$ 在 $G_s$ 上状态一定为 $0$。

  根据 $s$ 的定义可知。

- $(s,u_1),(u_1,u_2)$ 在 $G_s$ 上的状态一定不同。

  因为在图 $G_s$ 上和 $G_t$ 上每个点的度数均为 $1$，所以状态为 $1$ 且共端点的两条边不可能同时存在于一个图。所以必定在 $G_s$ 上一条边的状态为 $1$，另一条边在 $G_t$ 上状态为 $1$。

根据引理我们可以简单推出上述结论。同时，我们可以仿照第一个引理的证明过程说明 $(u_l,t)$ 这条边在 $G_s$ 上的状态为 $1$，这也意味着这条路径的长度（按照边数计算）一定为偶数。

也就是说，我们可以一开始直接从 $s$ 走到 $t$，使得原图只剩下若干个边的状态全为 $1$ 的环。现在我们考虑一个环该如何处理。

根据上面链的引理二的证明，我们可以类似的发现环的相邻两条边状态不同，且环长为偶数。因此我们如果可以直接走到这个环的一个端点问题就解决了。因为我们可以直接从这个环上绕一圈再下来，然后再原路返回。

现在的问题主要剩下了三个。

- 是否从每个点都能走到一个环。
- 是否可以原路返回。
- 步数是否足够。

第二个问题是最容易的，显然从 $u$ 走到 $v$ 再走回来，如果第一步合法，则后一步也合法，且不改变其他边的状态。

然后解决第三个问题。我们注意到我们每次实际上没必要直接走回原点，我们可以直接从走出偶环的端点开始继续搜索找其它环，这样每个点只会进一次出一次，故总步数实际上是 $O(nm)$ 的。

接下来考虑第一个问题，我对此有一个较为感性的证明，考虑对于一条非法路径，我们找出那个两侧均为状态为 $0$ 的边的点，我们让其向外走那条状态为 $1$ 的边，然后从接着向后增广，注意到这样的过程可以一直重复直到所有点都被经过，所以这个结论是正确的。在讨论区里好像有一些较为严谨的分讨证法，大家可以研究一下。


# Part 3：代码

```cpp
bool membg=0;

constexpr int N=2e3+7,dx[4]={-1,1,0,0},dy[4]={0,0,-1,1};
constexpr char direct[4]={'U','D','L','R'};
int n,m,sx,sy,tx,ty;
tuple<short,short,char>eS[N][N],eT[N][N];
tuple<short,short,char>eG[N][N][4],eD[N][N][2];
char str[N][N];
bool key[N][N],vis[N][N];

bool memed=0;

void move(int &x,int &y){
	key[x][y]=0;putchar(direct[get<2>(eD[x][y][0])]);
	tie(x,y,*new int)=eD[x][y][0];key[x][y]=0;
	tie(x,y,*new int)=eD[x][y][1];key[x][y]=0;
}

void move(int Sx,int Sy,int Tx,int Ty){
	int ux=Sx,uy=Sy;
	while(ux!=Tx||uy!=Ty)
		move(ux,uy);
}

void dfs(int x,int y){
	vis[x][y]=1;
	for(int d=0;d<4;d++){
		auto [vx,vy,vd]=eG[x][y][d];
		if(!vx)continue;
		if(vis[vx][vy])continue;
		if(key[vx][vy]){
			auto [Sx,Sy,Sd]=eD[vx][vy][1];
			auto [Tx,Ty,Td]=eD[vx][vy][0];
			putchar(direct[vd]);
			move(Sx,Sy,Tx,Ty);
			putchar(direct[get<2>(eD[Tx][Ty][0])]);
			key[vx][vy]=0;
		}
		vis[vx][vy]=1;
		tie(vx,vy,*new int)=eT[vx][vy];
		auto [vvx,vvy,vvd]=eT[vx][vy];
		if(vvx==0||vis[vx][vy])continue;
		putchar(direct[vd]);
		if(key[vx][vy]){int p=vx,q=vy;move(p,q),move(p,q,x,y);}
		else dfs(vx,vy);
		putchar(direct[vvd]);
		
	}
}

void solve(){
	read(n,m);
	for(int i=1;i<=n;i++)scanf("%s",str[i]+1);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(str[i][j]=='<')     eS[i][j]=make_tuple(i,j+1,3);
			else if(str[i][j]=='>')eS[i][j]=make_tuple(i,j-1,2);
			else if(str[i][j]=='n')eS[i][j]=make_tuple(i+1,j,1);
			else if(str[i][j]=='u')eS[i][j]=make_tuple(i-1,j,0);
			else sx=i,sy=j,eS[i][j]=make_tuple(0,0,-1);
		}
	
	for(int i=1;i<=n;i++)scanf("%s",str[i]+1);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(str[i][j]=='<')     eT[i][j]=make_tuple(i,j+1,3);
			else if(str[i][j]=='>')eT[i][j]=make_tuple(i,j-1,2);
			else if(str[i][j]=='n')eT[i][j]=make_tuple(i+1,j,1);
			else if(str[i][j]=='u')eT[i][j]=make_tuple(i-1,j,0);
			else tx=i,ty=j,eT[i][j]=make_tuple(0,0,-1);
		}
	
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			for(int d=0;d<4;d++)
				eG[i][j][d]=make_tuple(i+dx[d],j+dy[d],d);
	
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(get<0>(eS[i][j])==0||get<0>(eT[i][j])==0)continue;
			if(eS[i][j]!=eT[i][j]){
				auto [si,sj,sd]=eS[i][j];
				auto [ti,tj,td]=eT[i][j];
				eD[i][j][0]=eT[i][j];
				eD[i][j][1]=eS[i][j];
				eD[ti][tj][0]=eT[ti][tj];
				eD[si][sj][1]=eS[si][sj];
				key[si][sj]=key[ti][tj]=key[i][j]=1;
			}
		}
	
	move(sx,sy,tx,ty);
	dfs(tx,ty);
	putchar('\n');
	return;
}
```

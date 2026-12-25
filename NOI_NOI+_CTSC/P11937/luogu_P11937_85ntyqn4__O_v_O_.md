首先容易发现，一定不会出现先在白格上跳，再走几步黑格，然后再上白格的情况，因为直接改为一直在白格上跳显然更优。那么我们的行动形如：先从起点走到一个白格，不停跳，直到走到一个我们满意的白格，最后沿着黑格走到终点（或者可以一开始就走黑格，这个特判掉）。

考虑什么样的白格会让我们决定不再继续跳。和 NOI D1T2 相同的结论，这样的白格一定是到终点需要跳黑格的步数最小的若干个点（有可能有些白格周围都是白格，这时它们永远无法到终点）。那么我们把所有可能的白格按这个步数排序，从小到大加入，计算当前的答案取最小值即可。

如何计算答案？设共 $w$ 个白格，我们跳到其中 $x$ 个会停止，那么分为两个部分：首先要跳到这 $x$ 个中的一个，期望步数 $\frac{w}{x}$；然后从这 $x$ 个走到终点，设 $d_i$ 表示 $i$ 到终点的步数，那么期望步数 $\frac{1}{x}\sum\limits_{x}d_x$（因为跳到每个格的概率相同）。

然而测试样例发现这是不对的，容易看到还有一种特殊情况：如果一个白格四周都是黑格，那么我们需要两步才能再跳一次。于是我们同时维护出需要一步和两步的格的个数，列出方程即可解出此时的期望。

注意我们排序时，对于距离终点一样的格子，优先考虑一步就能再跳一次的格子。另外，答案还要加上起点和最近的白格的距离。这样本题就做完了。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e3+5;
struct A{int x,y;};
int T,n,m,a[N][N],di[N][N],vi[N][N];
int g[N][N],md,wt,fl[N][N],s1,p;
int dx[4]={0,1,0,-1},dy[4]={1,0,-1,0};
struct B{int di,fl;}pt[N*N];
struct F{
	int x,y;
	bool operator<(const F&t)const{
		return x*t.y<y*t.x;
	}
}an;
void bfs(){//处理出终点和每个黑格的距离
	queue<A>q;q.push({n,m}),di[n][m]=0;
	while(!q.empty()){
		A u=q.front();q.pop();
		int x=u.x,y=u.y;
		if(vi[x][y])continue;vi[x][y]=1;
		for(int i=0;i<4;i++){
			int tx=x+dx[i],ty=y+dy[i];
			if(tx<=0||tx>n||ty<=0||ty>m)continue;
			if(vi[tx][ty]||a[tx][ty])continue;
			di[tx][ty]=di[x][y]+1,q.push({tx,ty});
		}
	}
}
signed main(){
	ios::sync_with_stdio(0),cin>>T;
	while(T--){
		cin>>n>>m,md=1e9,an={md,1},s1=wt=p=0;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				vi[i][j]=fl[i][j]=0;
				g[i][j]=di[i][j]=1e9;
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				char c;cin>>c;
				a[i][j]=(c=='B'),wt+=a[i][j];
			}
		}
		bfs();
		if(di[1][1]!=1e9)an={di[1][1],1};//直接走
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(!a[i][j])continue;
				for(int k=0;k<4;k++){
					int tx=i+dx[k],ty=j+dy[k];
					if(a[tx][ty])fl[i][j]=1;//周围有无黑格
					if(tx<=0||tx>n||ty<=0||ty>m||a[tx][ty])continue;
					g[i][j]=min(g[i][j],di[tx][ty]+1);//每个白格直接走黑格到终点的最小步数
				}
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(!a[i][j])continue;
				md=min(md,i+j-3),s1+=fl[i][j];
                //md:起点到某白格的最小距离，s1:只需跳一步的格子数
			}
		}
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++)
				pt[++p]={g[i][j],fl[i][j]};
		sort(pt+1,pt+p+1,[=](B x,B y){
			if(x.di!=y.di)return x.di<y.di;
			return x.fl<y.fl;
		});
		int cn=0,su=0;
		for(int i=1;i<=p;i++){
			if(pt[i].di==1e9)break;
			s1-=pt[i].fl,cn++,su+=pt[i].di;
			if(cn==0)continue;
			F no={2*wt-s1-cn+su,cn};
			no.x+=md*no.y,an=min(an,no);
		}
		int tp=__gcd(an.x,an.y);
		cout<<an.x/tp<<'/'<<an.y/tp<<'\n';
	}
	return 0;
}
```

这道大模拟还是有很多细节要注意了。~~我调了一个晚上+一个早上。~~

以下是作者在写代码和看讨论区时看到的细节，不保证所有都有，可以再看一些别的题解和讨论区结合一下。
- 雄老鼠是 `X`，雌老鼠是 `Y`。（但雄老鼠的染色体不应该是 `XY` 吗？）
- 成年老鼠生小老鼠时，休息完后会先走一步，不论是前进还是转弯，而非继续生小老鼠。
- 先处理武器，再繁殖，然后出生，最后移动。
- 强力炸弹的上下左右 L 是不会拐弯的，炸到的是同行同列而且距离在 L 以内的并且可以直线通过管道到达的位置的老鼠。
- 神秘射线会停掉所有活动，包括小老鼠长大，但不会打断生小老鼠的过程，只会暂停。昏迷时不算大老鼠的休息时间。
- 大老鼠开始生小老鼠的条件的条件是一个位置**只有**两只异性成年老鼠，而且没有昏迷。
- 时间从 0 开始。
- 定时炸弹可以理解为晚了 3 时间的瞬爆雷。

::::success[code]
我的代码实现可能和正常的有点不一样。~~但是能冲过去就行了。~~

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=1e5+5,maxm=55;
int n,m,k,L,R,Lim,P,T;
struct mice
{
	int age,way,x,y,xy,sleep,cd,cs,hp;
	//age:年龄
	//x、y:坐标
	//xy:性别
	//sleep:昏迷时长 
	//cd:生小老鼠的过程
	//cs:遇到岔路的次数
	//hp:是否存活 
}aa[maxn];
struct boom//武器 
{
	int x,y,d;//武器放置的位置和种类 
};
vector<boom>gun[1005];//记录每个时间的武器 
boom make_boom(int x,int y,int d)
{
	boom O;
	O.x=x,O.y=y,O.d=d;
	return O;
}
int c[maxm][maxm];//管道图 
int cx[maxm][maxm],cy[maxm][maxm],bx[maxm][maxm],by[maxm][maxm];
int dx[4]={-1,0,1,0};
int dy[4]={0,1,0,-1};
void sz()//生殖配对 
{
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cx[i][j]=cy[i][j]=bx[i][j]=by[i][j]=0;
	for(int i=1;i<=k;i++)
	{
		if(aa[i].hp)
		{
			if(aa[i].xy==0)cx[aa[i].x][aa[i].y]++,bx[aa[i].x][aa[i].y]=i;
			else cy[aa[i].x][aa[i].y]++,by[aa[i].x][aa[i].y]=i;
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(cx[i][j]==1 && cy[i][j]==1)//如果只有2只异性老鼠 
			{
				int A=bx[i][j],B=by[i][j];
				if(aa[A].age<5 || aa[B].age<5 || aa[A].sleep || aa[B].sleep || aa[A].cd || aa[B].cd)continue;//判断是否符合条件 
				aa[A].cd=4,aa[B].cd=4;//设为 4 是因为我在配对后进行 birth，在一个时刻内又减了 1 
			}
		}
	}
}
void birth()//老鼠出生及生殖过程 
{
	for(int i=1;i<=k;i++)
	{
		if(!aa[i].cd || !aa[i].hp)continue;
		if(aa[i].sleep)continue;
		aa[i].cd--;
		if(aa[i].cd==1)//生小老鼠，并且还要休息一个时间 
		{
			if(aa[i].xy)continue;//只让雌老鼠生，避免重复 
			int x=aa[i].x,y=aa[i].y;
			for(int j=0;j<4;j++)
			{
				if(c[x][y]&(1<<j))
				{
					k++;
					aa[k].x=x,aa[k].y=y;
					aa[k].age=0,aa[k].hp=1,aa[k].cs=0,aa[k].way=j;
					if(j%2==0)aa[k].xy=1;//判断小老鼠性别 
					else aa[k].xy=0;
				}
			}
		}
	}
}
void move()
{
	for(int i=1;i<=k;i++)
	{
		if(aa[i].sleep)continue;
		if(aa[i].cd)continue;
		if(!aa[i].hp)continue;//存活并且未昏迷而且不在生小老鼠 
		aa[i].age++;//年龄增加 
		int x=aa[i].x,y=aa[i].y;
		if(c[x][y]&(1<<aa[i].way))//直走 
		{
			aa[i].x=x+dx[aa[i].way];
			aa[i].y=y+dy[aa[i].way];
			continue;
		}
		int way=aa[i].way;
		if((c[x][y]&(1<<(way+3)%4)) && (c[x][y]&(1<<(way+1)%4)))//岔路 
		{
			aa[i].cs++;
			if(aa[i].cs%2==1)aa[i].way=(aa[i].way+3)%4;//判断左转or右转 
			else aa[i].way=(aa[i].way+1)%4;
			continue;
		}
		if(c[x][y]&(1<<(way+3)%4))//左转 
		{
			aa[i].way=(aa[i].way+3)%4;
			continue;
		}
		if(c[x][y]&(1<<(way+1)%4))//右转 
		{
			aa[i].way=(aa[i].way+1)%4;
			continue;
		}
		aa[i].way=(aa[i].way+1)%4;//死路右转 
	}
}
int A[maxm][maxm];
void qlzd(int x,int y)//强力炸弹 
{
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)A[i][j]=0;
	A[x][y]=1;
	for(int i=0;i<4;i++)//计算哪些位置可以炸到 
	{
		int xx=x,yy=y;
		for(int j=1;j<=L;j++)
		{
			if(!(c[xx][yy]&(1<<i)))break;
			xx=xx+dx[i],yy=yy+dy[i];
			if(xx>n || xx<1 || yy>m || yy<1)break;
			A[xx][yy]=1;
		}
	}
	for(int i=1;i<=k;i++)
	{
		if(!aa[i].hp)continue;
		if(A[aa[i].x][aa[i].y])aa[i].hp=0;
	}
}
void smsx(int x,int y)//神秘射线 
{
	for(int i=1;i<=k;i++)
	{
		if(!aa[i].hp)continue;
		if(sqrt(1.0*(aa[i].x-x)*(aa[i].x-x)+(aa[i].y-y)*(aa[i].y-y))<=R)aa[i].sleep+=3;
	}
}
void dszd(int x,int y)//定时炸弹 
{
	for(int i=1;i<=k;i++)
	{
		if(!aa[i].hp)continue;
		if(aa[i].x==x && aa[i].y==y)aa[i].hp=0;
	}
}
void swzd(int x,int y)//生物炸弹 
{
	for(int i=1;i<=k;i++)
	{
		if(!aa[i].hp)continue;
		if(aa[i].x==x && aa[i].y==y)aa[i].xy^=1;
	}
}
signed main()
{
//    freopen("mouse.in","r",stdin);
//    freopen("mouse1.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>L>>R>>n>>m;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			cin>>c[i][j];
		}
	}
	cin>>k;
	for(int i=1;i<=k;i++)
	{
		char way,xy;
		cin>>aa[i].x>>aa[i].y>>way>>xy;
		if(way=='E')aa[i].way=1;
		if(way=='S')aa[i].way=2;
		if(way=='W')aa[i].way=3;
		if(way=='N')aa[i].way=0;
		if(xy=='X')aa[i].xy=1;
		else aa[i].xy=0;
		aa[i].hp=1;
		aa[i].age=114;
	}
	cin>>P>>Lim;
	while(P--)
	{
		int d,t,x,y;
		cin>>d>>t>>x>>y;
		if(d==3)t+=3;//定时炸弹可以理解为在 t+3 的瞬爆雷 
		gun[t].push_back(make_boom(x,y,d));
	}
	cin>>T;
	sz();//在刚开始处理生殖配对 
	for(int i=0;i<T;i++)
	{
		for(int j=0;j<gun[i].size();j++)//处理武器 
		{
			int x=gun[i][j].x,y=gun[i][j].y,d=gun[i][j].d;
			if(d==1)qlzd(x,y);
			if(d==2)smsx(x,y);
			if(d==3)dszd(x,y);
			if(d==4)swzd(x,y);
		}
		birth(); 
		move();
		sz();
		for(int j=1;j<=k;j++)if(aa[j].sleep)aa[j].sleep--;//接触昏迷 
		int s=0;
		for(int j=1;j<=k;j++)if(aa[j].hp)s++;//判断是否超上限 
		if(s>Lim)
		{
			cout<<-1;
			return 0;
		}
	}
	int s=0;
	for(int j=1;j<=k;j++)if(aa[j].hp)s++;
	cout<<s;
	return 0;
}
```

::::

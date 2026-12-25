# P3342 [ZJOI2014] 璀灿光华 题解

## 题意：

给你 $a^3$ 个小立方体，并且告诉你每个小立方体的邻接的立方体的编号，和它自己的美丽值，需要你把他拼回原来的那样子，拼完后，其中有 $n$ 个立方体（即该小立方体的美丽值为 $0$）会向上下左右前后六个方向中随机选择一个方向发射穿透光（其实往哪个方向发射是可以由你来决定的），被光照到的小立方体就会散发出自己的美丽值，需要你最小化和最大化这个美丽值。

## 思路：

bfs+dfs。

这道题最大的难点就在于怎么复原原来的大立方体。

具体怎么做呢，各位可以先思考一下。

接下来，我给出做法：

bfs 用于复原立方体，dfs 用于统计分数。

第一步、我们需要确定整个大立方体的角块（只需要确定一个就可以了），并把它放到队列里准备广搜（因为只有角块是可以确定的），为什么呢？因为我们可以依着角块的邻接块慢慢的把立方体复原。

第二步、我们把队列里的块的邻接块也放入队列，同时进行构建立方体，有几个要点如下：

第一、如果该块是角块，不用管邻接块的具体位置，因为改变两个邻接块的位置，只是将整个立方体翻转了一下，不会造成什么影响，我们可以拿出立方体的一个面来解释。

![](https://cdn.luogu.com.cn/upload/image_hosting/sz8y300m.png)

可以看到，只是沿着红线把整个立方体翻转了，但这只是一个面，其实运用一下空间想象力，一个立方体也是一样的，所以如果这一块是角块，不管它的邻接块怎么放置也并不会造成什么影响，但是这只适用于这块角块是我们一开始放到队列里的角块，其他被遍历到的角块并不适用。

其次，对于其他的块，我们需要检测这块可不可以放在我们目前尝试放置的位置，假设我们现在放置到的块的编号为 $o$，目前尝试放置的位置是 $(x,y,z)$。需要满足 $o$ 的邻接块中在 $(x,y,z)$ 的邻接块中也有，具体可以看代码。

接下来，我们只需要反复执行第二步，直到整个立方体都被填充完毕。

之后就是比较简单的 dfs 了，暴力 dfs 每一个可能发光的小立方体，枚举是往哪个方向发射的穿透光，之后统计答案，记录最小值最大值即可。

## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long N=75;
long long a[N][N][N],n,xx[6]={1,-1,0,0,0,0},yy[6]={0,0,-1,1,0,0},zz[6]={0,0,0,0,-1,1},lt,maxn=-1,minn=1e18;
bool b1[N*N*N];
long long b2[N][N][N];
struct position{
	long long x,y,z;
};
map <long long,position> mp;
struct uuu{
	long long g,a[7],o;
}dot[N*N*N];
struct uu{
	long long x,y,z;
};
long long light[N*N*N],tpl; 
void input(long long pos)//阴间输入
{
	dot[pos].o=-1;
	string s;
	getline(cin,s);
	stringstream ss(s);
	string str;
	while(ss>>str)
	{
		long long num=0;
		for(long long i=0;i<str.length();i++)
		{
			num*=10;
			num+=str[i]-'0';
		}
		if(dot[pos].o==-1)
		{
			dot[pos].o=0;
			dot[pos].g=num;
		}else
		{
			dot[pos].o++;
			dot[pos].a[dot[pos].o]=num;
		}
	}
}
bool check1(long long x,long long y,long long z)//判断这个块合不合法（在不在范围内）
{
	if(x>=1 && x<=n && y>=1 && y<=n && z>=1 && z<=n)
	{
		return true;
	}else
	{
		return false;
	}
}
long long check2(long long pos,long long x,long long y,long long z,long long last)//求把第pos个点放在{x,y,z}这个地方合不合法 
{
	long long cnt=0;
	for(long long i=0;i<6;i++)//枚举该点的邻接点 
	{
		long long nx=x+xx[i],ny=y+yy[i],nz=z+zz[i];
		if(!check1(nx,ny,nz))
		{
			continue;
		}
		bool fl=false,fl2=false;
		for(long long j=1;j<=dot[pos].o;j++)
		{
			if(a[nx][ny][nz]==dot[pos].a[j])//找到了
			{
				fl=true;
				cnt++;
				break;
			}else if(a[nx][ny][nz]!=0 && a[nz][ny][nz]!=last)
			{
				fl2=true;
			}
		}
		if(!fl && fl2)
		{
			return -1;
		}
	}
	return cnt;
}
void build()//复原大立方体
{
	long long p=0;
	for(long long i=1;i<=n*n*n;i++)
	{
		if(dot[i].o==3)//确定角块 
		{
			p=i;
			break;
		}
	}
	a[1][1][1]=p;
	queue <uu> q;
	q.push((uu){1,1,1});//把第一个角块放到队列里
	b1[p]=true;//标记这个块已经被使用过
	while(!q.empty())//bfs复原大立方体
	{
		long long size=q.size();
		for(long long i=0;i<size;i++)
		{
			long long x=q.front().x,y=q.front().y,z=q.front().z;
			q.pop();
			mp[a[x][y][z]]=(position){x,y,z};
			for(long long j=0;j<6;j++)//枚举现在可以放置方块的位置
			{
				long long nx=x+xx[j],ny=y+yy[j],nz=z+zz[j];
				if(!check1(nx,ny,nz) || a[nx][ny][nz])
				{
					continue;
				}
				for(long long k=1;k<=dot[a[x][y][z]].o;k++)//枚举如果把第dot[a[x][y][z].a[k]个块放在{nx,ny,nz}合不合法，如果可以放在这里的先不放，留着备用 
				{
					if(b1[dot[a[x][y][z]].a[k]])//如果这个块被使用过，直接结束
					{
						continue;
					}
					long long ck=check2(dot[a[x][y][z]].a[k],nx,ny,nz,a[x][y][z]);
					if(ck>=2)//只有旁边邻接的块超过两个才可以说明这个块一定是放在这里的，不是>=1的原因是因为我这个块肯定是由一个块转移过来的，那么这个块和我现在的这个块一定是相邻的，要排除掉这个块才行。
					{
						a[nx][ny][nz]=dot[a[x][y][z]].a[k];
						q.push((uu){nx,ny,nz});
						b1[dot[a[x][y][z]].a[k]]=true;
						break;
					}
				}
			}
			for(long long j=1;j<=dot[a[x][y][z]].o;j++)//放置不知道放在那里的块
			{
				long long v2=dot[a[x][y][z]].a[j],nx,ny,nz;
				if(b1[v2])
				{
					continue;
				}
				for(long long k=0;k<6;k++)//枚举这些块可以放置的位置，其中一定是有位置是满足的
				{
					nx=x+xx[k],ny=y+yy[k],nz=z+zz[k];//判断能不能放
					if(!check1(nx,ny,nz) || a[nx][ny][nz])
					{
						continue;
					}
					a[nx][ny][nz]=v2;
					break;
				}
				q.push((uu){nx,ny,nz});//压入队列
				b1[v2]=true;//标记使用过
			}
		}
	}
}
void dfs(long long pos,long long sum)//dfs找最大最小值
{
	if(pos>lt)
	{
		if(sum<minn)
		{
			minn=sum;
		}
		if(sum>maxn)
		{
			maxn=sum;
		}
		return ;
	}
	long long tp;
	position zb=mp[light[pos]];
	for(long long i=0;i<6;i++)//枚举往哪个方向发射穿透光
	{
		long long nx=zb.x,ny=zb.y,nz=zb.z,o=0;
		tp=0;
		while(check1(nx,ny,nz))//统计答案
		{
			b2[nx][ny][nz]++;
			if(b2[nx][ny][nz]==1)
			{
				o+=dot[a[nx][ny][nz]].g;
			}
			nx+=xx[i],ny+=yy[i],nz+=zz[i];
		}
		dfs(pos+1,sum+o);
		nx=zb.x,ny=zb.y,nz=zb.z;
		while(check1(nx,ny,nz))//回溯
		{
			b2[nx][ny][nz]--;
			nx+=xx[i],ny+=yy[i],nz+=zz[i];
		}
	}
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	string pp;
	getline(cin,pp);
	for(long long i=1;i<=n*n*n;i++)
	{
		input(i);
	}
	build();
	for(long long i=1;i<=n*n*n;i++)
	{
		if(!dot[i].g)
		{
			lt++;
			light[++tpl]=i;
		}
	}
	dfs(1,0);
	cout<<minn<<" "<<maxn;
	return 0;
}
```

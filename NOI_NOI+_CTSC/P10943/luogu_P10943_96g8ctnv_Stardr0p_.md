# Going home 题解

## [题目传送门](https://www.luogu.com.cn/problem/P10943)

比较板的二分图带权匹配。

题解区大佬都是用的费用流啊，~~然而因为蒟蒻不会~~，所以在这里给出一份用 KM 的做法。

（蒟蒻第一次写题解，写的不好勿喷 QwQ）

## 题目大意

一个 $n \times m$ 的地图，上面有等量的人和房子，每个人走到每个房子的费用为人和房子之间的曼哈顿距离（就是 $x$ 坐标之差与 $y$ 坐标之差的和），求让这些人都走到房子里的最小费用。

## 建模

发现一个人最多只能进一个房子，一个房子也最多只能进一个人，于是想到**匹配问题**，在人和房子之间建边，代价为上面提到的曼哈顿距离。又因为人只能进入房子~~而不能进入人~~，房子也不可以进入房子，所以容易发现我们建出来的图是一个**二分图**，其中人为左部点，房子为右部点（当然你要交换一下那也没问题）。于是图就这样建好了（是不是非常简单）。

## 算法

因为人和房子可以一一对应，满足完备匹配，KM 算法直接跑就可以了，具体见代码。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105,M=105;
int e[N][M]; //因为图比较小所以直接邻接矩阵存边即可
int n,m;
int match[2*N]; //match 是匹配的点
int lmark[N],rmark[N]; //顶标
int ltree[N],rtree[N]; //时间戳标记
int times; //时间戳
int cntn=0,cntm=0;
bool dfs(int u) //KM 板子，不会的可以右转去做模板题
{
	ltree[u]=times;
	for(int i=1;i<=n;i++)
	{
		if(lmark[u]+rmark[i]==e[u][i] && rtree[i]!=times)
		{
			rtree[i]=times;
			if(match[i]==0 || dfs(match[i]))
			{
				match[i]=u;
				return true;
			}
		}
	}
	return false;
}
void update()
{
	int a=1<<30;
	for(int i=1;i<=n;i++)
	{
		if(ltree[i]==times)
		{
			for(int j=1;j<=n;j++)
			{
				if(rtree[j]!=times) a=min(a,lmark[i]+rmark[j]-e[i][j]);
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(ltree[i]==times) lmark[i]-=a;
		if(rtree[i]==times) rmark[i]+=a;
	}
}
string mp[N]; //地图
int pos1[N][2]; //代表人的点
int pos2[N][2]; //代表房子的点
int main(){
	while(1)
	{
		cin>>n>>m;
		if(n==0 && m==0) break;
		cntn=cntm=0;
		memset(match,0,sizeof(match)); //一定要清空！！！
		memset(lmark,0,sizeof(lmark));
		memset(rmark,0,sizeof(rmark));
		memset(e,0,sizeof(e));
		string s;
		for(int i=1;i<=n;i++)
		{
			cin>>mp[i];
		}
		for(int i=1;i<=n;i++)
		{
			for(int j=0;j<m;j++)
			{
				if(mp[i][j]=='H') //存点
				{
					cntm++;
					pos2[cntm][0]=i;
					pos2[cntm][1]=j+1;
				}
				else if(mp[i][j]=='m') //存点
				{
					cntn++;
					pos1[cntn][0]=i;
					pos1[cntn][1]=j+1;
				}
			}
		}
		n=cntn; //一定要注意这一步，或者你也可以把后面的n用cntn替换掉，这样只是为了写起来简单
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				e[i][j]=-(abs(pos1[i][0]-pos2[j][0])+abs(pos1[i][1]-pos2[j][1]));
                //计算代价，一定要取负值，这样才能求最小代价
			}
		}
		for(int i=1;i<=n;i++)
		{
            lmark[i]=-2e9; //初始赋值极小值，但是数据过水，不加这句好像也能过？
			for(int j=1;j<=n;j++)
			{
				lmark[i]=max(lmark[i],e[i][j]); //初始化顶标
			}
		}
        //KM
		for(int i=1;i<=n;i++)
		{
			while(1)
			{
				times++;
				if(dfs(i)) break;
				else update();
			}
		}
		int sum1=0;
		for(int i=1;i<=n;i++) sum1-=lmark[i]+rmark[i]; //注意因为是负值所以用-=
		cout<<sum1<<endl;
	}
	return 0;
}
```

看到这里的帮我申请加强数据~~以便把我卡掉~~

感谢观看~

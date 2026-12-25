## 问候

简单题。蓝题和紫题还是有区别。

## 析

这种题你看搜索不行就一眼图论建模好了。跑源点汇点最短路。

考虑咋走。相邻的空地互相连 2 的边。因为我可以一下走到头，然后返回来。冰块旁的空地被一个极长的，背对冰块的空地段连 1 的边。因为可以直接走。

然后就做完了。

## 码

模块化以获得更短的码长。

```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 1005
#define endl "\n"
#define nullptr 0
#define rep(i ,a ,b) for (int i = a ;i <= b ;i ++)
#define per(i ,a ,b) for (int i = b ;i >= a ;i --)
#define vt vector
#define pb push_back
#define pii pair <int ,int>
#define I ios :: sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int n ,m ,s ,t ,r1 ,r2 ,c1 ,c2 ,dt[5][2] = {{0 ,0} ,{0 ,1} ,{1 ,0} ,{0 ,- 1} ,{- 1 ,0}};


int hash (int x ,int y)
{
	return (x - 1) * m + y;
}


vt <pii > vec[maxn * maxn];


string gr[maxn];


void adde (int u ,int v ,int w)
{
	vec[u].pb ({v ,w});
	// vec[v].pb ({u ,w});
	return ;
}


bool ck (int x ,int y)
{
	return (x <= 0 || x > n || y <= 0 || y > m || gr[x][y] == '#');
}


void Tututu (int x ,int y ,int fx)
{
	if (ck (x ,y))
		return ;
	int curx = x + dt[fx][0] ,cury = y + dt[fx][1];
	while (! ck (curx ,cury))
	{
		adde (hash (curx ,cury) ,hash (x ,y) ,1);
		curx = curx + dt[fx][0] ,cury = cury + dt[fx][1];
	}
	return ;
}


struct node
{
	int v ,w;
	
	friend bool operator < (node x ,node y)
	{
		return x.w > y.w;
	}

} ;


priority_queue <node> q;


int dis[maxn * maxn];


int Dijkstra (int sx ,int tx)
{
	rep (i ,1 ,n)
		rep (j ,1 ,m)
			dis[hash (i ,j)] = 1e16;
	dis[sx] = 0;
	q.push ({sx ,0});

	while (! q.empty ())
	{
		node zc = q.top ();
		q.pop ();
		int u = zc.v;
		for (pii pr : vec[u])
		{
			int v = pr.first ,w = pr.second;
			if (dis[u] + w < dis[v])
			{
				dis[v] = dis[u] + w;
				q.push ({v ,dis[v]});
			}
		}
	}

	return (dis[tx] < 1e16) ? dis[tx] : (- 1);
}


signed main()
{
	I AK CSP

	freopen ("Demarcation.in" ,"r" ,stdin);
	freopen ("Demarcation.out" ,"w" ,stdout);

	cin >> n >> m;
	rep (i ,1 ,n)
		cin >> gr[i] ,gr[i] = "$" + gr[i];
	cin >> r1 >> r2 >> c1 >> c2;
	s = hash (r1 ,r2) ,t = hash (c1 ,c2);
	
	rep (i ,1 ,n)
		rep (j ,1 ,m)
			if (gr[i][j] == '#')
			{
				Tututu (i - 1 ,j ,4);
				Tututu (i + 1 ,j ,2);
				Tututu (i ,j - 1 ,3);
				Tututu (i ,j + 1 ,1);
			}
	
	
	rep (i ,1 ,n)
		rep (j ,1 ,m)
			rep (fx ,1 ,4)
			{
				int x = i + dt[fx][0] ,y = j + dt[fx][1];
				if (ck (x ,y))
					continue ;
				adde (hash (i ,j) ,hash (x ,y) ,2);
			}

	cout << Dijkstra (s ,t) << endl;

	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.



```

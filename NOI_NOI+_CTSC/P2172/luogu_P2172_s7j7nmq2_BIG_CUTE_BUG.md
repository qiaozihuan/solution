[题传](https://www.luogu.com.cn/problem/P2172)

## 思路

可以从任意点开始走，所以从源点向每个点连边 $+\infty$。

每个点当且仅当走一次，所以拆点，下界为 $1$，上界为 $1$。

每个点都可以停，所以每个点都向汇点连边 $+\infty$。

每个点再向自己可以走到的点连边，容量大于等于 $1$ 就行。

要求流量最小，实际就是很板的上下界最小流。

## Code

```cpp
//拆点过后跑下界最小流 
#include<bits/stdc++.h>
using namespace std;
const int N= 1e4+ 5, M= 1e5+ 5, inf= 1e8;
int dx[5], dy[5];
int n, m, r, c, s, t, S, T, f[M], e[M], nxt[M], cnt, head[N], cur[N], d[N], q[N];
bool arv[52][52];
void add(int u, int v, int w)
{
	e[cnt]= v, f[cnt]= w, nxt[cnt]= head[u], head[u]= cnt++;
	e[cnt]= u, f[cnt]= 0, nxt[cnt]= head[v], head[v]= cnt++;
}
bool bfs()
{
	int hh= 1, tt= 1;
	memset(d, -1, sizeof d);
	q[1]= S, cur[S]= head[S], d[S]= 0;
	while(hh<= tt)
	{
		int u= q[hh++];
		for(int i= head[u]; ~i; i= nxt[i])
		{
			if(d[e[i]]!= -1 || !f[i]) continue;
			d[e[i]]= d[u]+ 1, cur[e[i]]= head[e[i]];
			if(e[i]== T) return 1;
			q[++tt]= e[i];
		}
	}
	return 0;
}	
int find(int u, int lim)
{
	if(u== T) return lim;
	int flow= 0;
	for(int i= cur[u]; ~i && flow< lim; i= nxt[i])
	{
		cur[u]= i;
		if(d[e[i]]!= d[u]+ 1 || !f[i]) continue;
		int p= find(e[i], min(f[i], lim- flow));
		if(!t) d[e[i]]= -1;
		flow+= p, f[i]-= p, f[i^ 1]+= p;
	}
	return flow;
}
signed main()
{
	memset(head, -1, sizeof head);
	ios:: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin>> n>> m>> r>> c;
	dx[0]= r, dy[0]= c; dx[1]= r, dy[1]= -c; dx[2]= c, dy[2]= r; dx[3]= c, dy[3]= -r;
	char ch; t= n* m* 2+ 5; T= t+ 1; S= T+ 1;
	for(int i= 1; i<= n; i++) for(int j= 1; j<= m; j++) cin>> ch, arv[i][j]= (ch== '.');
	for(int i= 1; i<= n; i++) for(int j= 1; j<= m; j++) if(arv[i][j])
	{
		add(s, ((i- 1)* m+ j)<< 1, inf); add(((i- 1)* m+ j)<< 1| 1, t, inf);
		add(S, ((i- 1)* m+ j)<< 1| 1, 1); add(((i- 1)* m+ j)<< 1, T, 1);
		for(int k= 0; k< 4; k++)
		{
			int x= i+ dx[k], y= j+ dy[k];
			if(!arv[x][y] || x< 1 || y< 1 || x> n || y> m) continue;
			add(((i- 1)* m+ j)<< 1| 1, ((x- 1)* m+ y)<< 1, inf);
		}
	}
	add(t, s, inf);
	int res= 0, flow;
	while(bfs()) while(flow= find(S, inf)) res+= flow;
	res= f[cnt- 1]; f[cnt- 1]= f[cnt- 2]= 0; S= t; T= s;
	while(bfs()) while(flow= find(S, inf)) res-= flow;
	cout<< res;
	return 0;
}
```

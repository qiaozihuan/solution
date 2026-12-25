## 题意
国际象棋接龙。每步必须按规则吃掉一个棋子，最后剩下一个棋子。要求字典序最小。

## 分析
这种问题看着就很适合搜索：深度很小（最多吃 $9$ 次），而且我们可以按照字典序搜索。

具体地，每一步我们都找到当前所有可以操作的棋子对，按照字典序排序后依次尝试，不行就回溯。其余按题意模拟即可。这样每一步如果可行就是最优解，找到答案就可以直接输出了。

实现上，可以合并相同逻辑简化代码。

## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
#define x first
#define y second
const int N = 15;
const string ids = "NBRQK";
const int dx[][8] = {{-1,-1,-1,0,0,1,1,1},{-2,-2,-1,-1,1,1,2,2}},dy[][8] = {{-1,0,1,-1,1,-1,0,1},{-1,1,-2,2,-2,2,-1,1}};
int a[N],g[N][N],n,m;
string print(pair<int,int> x)
{
	return char(x.first + 'A' - 1) + to_string(x.second);
}
struct node
{
	int tp;
	pair<int,int> x,y;
	bool operator < (const node &w) const
	{
		if(print(x) != print(w.x)) return print(x) < print(w.x);
		return print(y) < print(w.y);
	}
};
vector<node> ans;
int flag;
bool check(int x,int y)
{
	return x >= 1 && x <= n && y >= 1 && y <= n && g[x][y]; 
}
void dfs(int dep)
{
	if(flag) return;
	if(dep == m)
	{
		for(auto x : ans) printf("%c: %s -> %s\n",ids[x.tp],print(x.x).c_str(),print(x.y).c_str());
		flag = 1;
		return;
	}
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= n; j ++)
			if(g[i][j])
			{
				vector<node> res;
				int tp = a[g[i][j]];
				if(tp % 4)
				{
					if(tp != 1)
					{
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i + x,j)) res.push_back({tp,{i,j},{i + x,j}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i - x,j)) res.push_back({tp,{i,j},{i - x,j}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i,j + x)) res.push_back({tp,{i,j},{i,j + x}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i,j - x)) res.push_back({tp,{i,j},{i,j - x}}),f = 0;
					}
					if(tp != 2)
					{
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i + x,j + x)) res.push_back({tp,{i,j},{i + x,j + x}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i - x,j + x)) res.push_back({tp,{i,j},{i - x,j + x}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i + x,j - x)) res.push_back({tp,{i,j},{i + x,j - x}}),f = 0;
						for(int x = 1,f = 1; f && x <= n; x ++)
							if(check(i - x,j - x)) res.push_back({tp,{i,j},{i - x,j - x}}),f = 0;
					}
				}
				else
					for(int k = 0; k < 8; k ++)
						if(check(i + dx[!tp][k],j + dy[!tp][k])) res.push_back({tp,{i,j},{i + dx[!tp][k],j + dy[!tp][k]}});
				sort(res.begin(),res.end());
				for(auto x : res)
				{
					int c = g[x.y.x][x.y.y];
					g[x.y.x][x.y.y] = g[x.x.x][x.x.y];
					g[x.x.x][x.x.y] = 0;
					ans.push_back(x);
					dfs(dep + 1);
					ans.pop_back();
					g[x.x.x][x.x.y] = g[x.y.x][x.y.y];
					g[x.y.x][x.y.y] = c;
				}
			}
}
int main()
{
	cin>>n>>m;
	for(int i = 1; i <= m; i ++)
	{
		string s,str;
		cin>>s>>str;
		a[i] = ids.find(s);
		g[str[0] - 'A' + 1][str[1] - '0'] = i;
	}
	dfs(1);
	if(!flag) puts("No solution");
	return 0;
}
```

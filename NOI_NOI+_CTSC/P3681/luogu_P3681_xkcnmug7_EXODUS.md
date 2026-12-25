# Part 1：前言

非常好题目，爱来自中国。





# Part 2：正文

首先考虑我们怎么样才能把一些盘子在某个柱子上排序。不妨设当前我们要把一些盘子在第 $(i,j)$ 个位置顺序排序，一个简单的想法是，我们让这些盘子在 $\{(x,y)\mid 1\leq x\leq i\land 1\leq y\leq j\land(x,y)\neq(i,j)\}$ 上倒序排序，然后每次在这些格子中找到编号最大的盘子，将其移到 $(i,j)$，反复直到所有盘子都被移到 $(i,j)$ 上为止。不难发现将这些盘子在 $(x,y)$ 上倒序排序是一个子问题，因此我们可以考虑设 $f(i,j,0/1)$ 表示在 $(i,j)$ 上最多能将多少盘子正序或倒序排序。显然有边界 $f(1,1,0)=f(1,1,1)=1$，转移为 $f(i,j,k)=\sum\limits_{x=1}^i\sum\limits_{y=1}^j[x\neq i\lor y\neq j]f(x,y,k\oplus 1)$。

经过计算，$f(6,6,0)=26928$。但是这样还不够，考虑进行一些优化。注意到我们实际上能将 $(1,2)$ 这个格子对两个盘子排序。具体而言，假设我们要正序排两个，考虑在 $(1,1)$ 的最上面两个盘子，如果当前第一个大于第二个，我们就一个一个移，否则一次移两个，倒序也可以类似出来。这样 $f(1,2,*)=f(2,1,*)=2$，此时 $f(6,6,0)=42960$，可以通过本题。

代码实现上，我们并不需要处理出来 $f$ 数组。我们可以视为在 $(1,1)$ 中可以冒出一些卡片，在特殊处理 $(1,1),(1,2),(2,1)$ 的前提下，在处理一个格子 $(i,j)$ 的时候，我们只需要以相反状态递归填满其左上角的格子，然后模拟移到其上即可。


# Part 3：代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define eb emplace_back
#define Debug(...) fprintf(stderr,__VA_ARGS__)
const int N=7;
int n,cnt;
vector<int>stk;
vector<int>card[N][N];
vector<tuple<int,int,int,int>>ans;
void arrive(int x,int y,int tx,int ty){while(x<tx)ans.eb(x,y,0,1),x++;while(y<ty)ans.eb(x,y,1,1),y++;}
void solve(int x,int y,int tp){
	if(x<=0||y<=0)return;
	// printf("%d %d %d\n",x,y,tp);
	// Sleep(100);
	if(x==1&&y==1){if(!stk.empty())card[1][1].eb(stk.back()),stk.pop_back();return;}
	if(x==1&&y==2){
		if(stk.empty())return;
		else if((int)stk.size()==1)ans.eb(1,1,1,1),card[x][y].eb(stk.back()),stk.pop_back();
		else{
			if(tp==0){
				int u=stk.back();stk.pop_back();
				int v=stk.back();stk.pop_back();
				if(u<v)ans.eb(1,1,1,2);
				else ans.eb(1,1,1,1),ans.eb(1,1,1,1);
				card[x][y].eb(max(u,v)),card[x][y].eb(min(u,v));
			}else{
				int u=stk.back();stk.pop_back();
				int v=stk.back();stk.pop_back();
				if(u<v)ans.eb(1,1,1,1),ans.eb(1,1,1,1);
				else ans.eb(1,1,1,2);
				card[x][y].eb(min(u,v)),card[x][y].eb(max(u,v));
			}
		}
		return;
	}
	if(x==2&&y==1){
		if(stk.empty())return;
		else if((int)stk.size()==1)ans.eb(1,1,0,1),card[x][y].eb(stk.back()),stk.pop_back();
		else{
			if(tp==0){
				int u=stk.back();stk.pop_back();
				int v=stk.back();stk.pop_back();
				if(u<v)ans.eb(1,1,0,2);
				else ans.eb(1,1,0,1),ans.eb(1,1,0,1);
				card[x][y].eb(max(u,v)),card[x][y].eb(min(u,v));
			}else{
				int u=stk.back();stk.pop_back();
				int v=stk.back();stk.pop_back();
				if(u<v)ans.eb(1,1,0,1),ans.eb(1,1,0,1);
				else ans.eb(1,1,0,2);
				card[x][y].eb(min(u,v)),card[x][y].eb(max(u,v));
			}
		}
		return;
	}
	for(int i=x;i>=1;i--)for(int j=y;j>=1;j--)if(i!=x||j!=y)solve(i,j,tp^1);
	if(tp==0){
		while(1){
			int px=0,py=0,val=0;
			for(int i=1;i<=x;i++)for(int j=1;j<=y;j++)if(i!=x||j!=y)
				if(!card[i][j].empty()&&(px==0||py==0||card[i][j].back()>val))
					val=card[i][j].back(),px=i,py=j;
			if(!px)break;
			card[px][py].pop_back(),card[x][y].eb(val),arrive(px,py,x,y);
		}
	}else{
		while(1){
			int px=0,py=0,val=0;
			for(int i=1;i<=x;i++)for(int j=1;j<=y;j++)if(i!=x||j!=y)
				if(!card[i][j].empty()&&(px==0||py==0||card[i][j].back()<val))
					val=card[i][j].back(),px=i,py=j;
			if(!px)break;
			card[px][py].pop_back(),card[x][y].eb(val),arrive(px,py,x,y);
		}
	}
	// Debug("%d %d %d\n",x,y,(int)card[x][y].size());
}
int main(){
	scanf("%d",&n);
	for(int i=1,x;i<=n;i++)scanf("%d",&x),stk.eb(x);
	const int X=6,Y=6;
	solve(X,Y,0);
	assert((int)card[X][Y].size()==n);
	for(auto [x,y,d,l]:ans)printf("%d %d %c %d\n",x,y,d==0?'D':'R',l);
	// for(auto x:card[6][6])printf("%d ",x);printf("\n");
	return 0;
}
```

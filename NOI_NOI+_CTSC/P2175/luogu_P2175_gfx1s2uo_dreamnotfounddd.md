#### 这是本蒟蒻第一篇题解，如有问题请指出，感谢。

首先观察题目，发现想要在图上考虑这种关系比较复杂。

所以，可以建反图试一下。

此时发现，有连边的就一定不能在同一队。

由此想到二分图，如果染色之后有相邻两边颜色相同，那么一定 `No solution`。

但是，此时的图在变成反图之后会变成多个图。

所以，我们考虑使用一个简单的 $dp$ ，这里就不过多解释了，具体请看代码。

$f_{i,j}$ 表示前 $i$ 个联通块中差为 $j$ 能否达成。

转移式： $f_{i,j} = f_{i-1,j-cnt_{i,1}+cnt_{i,0}} | f_{i-1,i-cnt_{i,0}+cnt_{i,1}}$

其中 $cnt_{i,0/1}$ 表示第 $i$ 个联通块两种颜色的点 / 人数。

```cpp
#include<bits/stdc++.h>
#define f(i,j) dp[i][j+4000]
typedef long long ll;
using namespace std;
const int maxn = 2007;
int n,g[maxn][maxn],hv[maxn],col[maxn],a[maxn][2],cnt=0,vis[maxn];
bool dp[maxn][maxn*4];
void colorful(int u,int color,int id){
	col[u]=color;
	a[id][color]++;
	for(int v = 1;v<=n;v++){
		if(!g[u][v])continue;
		if(!vis[v]){
			if(col[v]==color){//同色且相邻则一定无解
				cout << "No solution\n";
				exit(0);
			}
			if(col[v]==-1)colorful(v,color^1,id);//没有染色就去染
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	memset(col,-1,sizeof col);
	for(int x,i = 1;i<=n;i++){//建反图
		memset(hv,0,sizeof hv);
		hv[i]=1;
		while(1){
			cin >> x;
			if(x==0)break;
			hv[x]=1;
		}
		for(int j = 1;j<=n;j++){
			if(hv[j])continue;
			g[i][j]=g[j][i]=1;
		}
	}
	for(int i = 1;i<=n;i++)//染色
		if(col[i]==-1)
			colorful(i,0,++cnt);
	f(0,0)=1;
	for(int i = 1;i<=cnt;i++){//dp
		for(int j = -2000;j<=2000;j++){
			f(i,j)=f(i-1,j-a[i][1]+a[i][0])|f(i-1,j-a[i][0]+a[i][1]);
		}
	}
	int ans1,ans2;
	for(int i = 0;i<=2000;i++){//答案
		if(f(cnt,i) | dp[cnt][i]){
			ans1=min((n-i)/2,n-(n-i)/2),ans2=max((n-i)/2,n-(n-i)/2);
			cout << ans1 << " " << ans2 << "\n";
			return 0;
		}
	}
	cout << "No solution\n";
	return 0;
}
```

# 题目大意

有一个由围栏围起来的 $N \times N$ 的网格图，分为潮湿点 ``*``，保护区域 ``x``，空地 ``.``。

一个点集被称为潮湿区域当且仅当：

1. 点集为一个四连通块。
2. **点数小于等于 $2N$**。
3. **与左边围栏和右边围栏都直接相邻**。
4. 属于两个不同潮湿区域的两个潮湿区域方格之间的**四连通距离至少为 $3$**。

当前一个点被称为合法点当且仅当：

1. 是**未被选择**的**与潮湿区域直接相邻**的空地。
2. 相邻的先前被选择的点与他对应的**不是同一个潮湿区域**。

两位选手轮流选点，不能选择者输，问先手还是后手赢。

# 解题思路

性质：一个空地只可能与一个潮湿区域相邻。

合法点：

* **第一类点**：一个潮湿区域周围的一圈，被左右围栏和保护区域分为若干段。

* **第二类点**：一个由潮湿区域和保护区域包裹的空地不规则连通块。

问题转换：

* **第一类点**：预处理每个极长合法连续段的长度。对于每个极大长条，每次选手选择一个与先前选过的点不相邻的点，大小不超过 $2N$。

* **第二类点**：由于潮湿区域方格不超过 $2N$ 个，所以也最多会围成大小为 $N$ 的连通块，状压即可。

发现这两类点可以都用 SG 函数解决，单个大小为 $m$ 连通块复杂度 $O(m2^m)$，最多有 $4$ 个连通块，完全能过。

如何合并这若干连通块的解？

运用 [SG 函数](https://www.cnblogs.com/zwfymqz/p/8469840.html) 即可。

附代码。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define pb push_back
#define ll long long
#define Clean(x) !x.empty()&&(x.shrink_to_fit(),x.clear(),1)
using namespace std;
using namespace __gnu_pbds;
char BEGIN;
namespace hwq{
	inline ll read(){ll x=0,f=0;char ch=getchar();while(!isdigit(ch)&&ch!='-') ch=getchar();if(ch=='-') f=1,ch=getchar();while(isdigit(ch)) x=(x<<3)+(x<<1)+ch-48,ch=getchar();return f?-x:x;}
	const int MAXN=25;
	int n;
	int fa[MAXN*MAXN];
	int dx[4]={0,0,-1,1},dy[4]={-1,1,0,0};
	#define id(x,y) ((x-1)*n+y)
	char s[MAXN][MAXN];
	inline int find(int x){return fa[x]?(fa[x]=find(fa[x])):x;}
	inline void merge(int x,int y){(x=find(x))!=(y=find(y))?fa[y]=x:0;}
	int col[MAXN][MAXN];
	bool vis[MAXN][MAXN],flag[1<<20];
	int id[MAXN][MAXN],cnt,f[1<<20],g[1<<20][25],to[MAXN];
	inline void dfs(int x,int y){
		vis[x][y]=1,id[x][y]=cnt++,to[id[x][y]]=1<<id[x][y];
		for(int i=0;i<4;i++){
			int tx=x+dx[i],ty=y+dy[i];
			if(x<1||y<1||x>n||y>n||col[x][y]!=col[tx][ty]) continue;
			if(!vis[tx][ty]) dfs(tx,ty);
			to[id[x][y]]|=1<<id[tx][ty];
		}
//		printf("(%d,%d) %d -> %d\n",x,y,id[x][y],to[id[x][y]]);
	}
	auto dg=[](const int &x,const int &k){return (x>>k)&1;};
	inline int SG(int s){
//		printf("SG(%d,%d) %d\n",x,s,f[x][s]);
		if(!s) return 0;
		if(flag[s]) return f[s];
		for(int i=0;i<=cnt;i++) g[s][i]=0;
		for(int i=0;i<cnt;i++) if(dg(s,i)) g[s][SG(s^(s&to[i]))]=1;
		f[s]=0;
		while(g[s][f[s]]) f[s]++;
		return flag[s]=1,f[s];
	}
	int main(){
		n=read();
		for(int i=1;i<=n;i++) scanf("%s",s[i]+1);
		for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) if(s[i][j]=='*') for(int k=0;k<4;k++){
			int x=i+dx[k],y=j+dy[k];
			if(x<1||y<1||x>n||y>n||s[x][y]!='*') continue;
			merge(id(i,j),id(x,y));
		}
		for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) if(s[i][j]=='.') for(int k=0;k<4;k++){
			int x=i+dx[k],y=j+dy[k];
			if(x<1||y<1||x>n||y>n||s[x][y]!='*') continue;
			col[i][j]=find(id(x,y));
			break;
		}
		int ans=0;
		for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) if(col[i][j]&&!vis[i][j]){
			cnt=0,dfs(i,j);
			for(int i=0;i<(1<<cnt);i++) flag[i]=0;
			ans^=SG((1<<cnt)-1);
//			printf("ans : %d\n",ans);
		}
		printf("%s",ans?"First player will win":"Second player will win");
		return 0;
	}
}
char END;
signed main(){
#ifdef HQXXG
	printf("Memory : %lld MB\n",(&BEGIN-&END)>>20);
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
#endif
	hwq::main();
	return 0;
}
/*
*/
```

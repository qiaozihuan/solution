非常神的题。

开题第一眼感觉是裸的树上背包，复杂度 $O(nk^2)$，缝上暴力和性质可以拿到 56 分。

这里给出部分分代码：[56pts](https://www.luogu.com.cn/paste/k0y6zi9s)。

直接陷入迷惑之中，感觉不可能优化了。

~~开题解~~发现在做树上背包的时候，只要子树内有给工资，无论在哪个位置都会使这个点必须给奖金。

从而想到使用 dfs 序处理该问题，因为子树内的的任何点如果选那么我们都认为是等价的，就可以直接将答案转移到子树的 $ed+1$ 的位置，其余的就是传统背包了（选或不选），时间复杂度为 $O(nk)$。

具体实现可以看代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define R1 register
#define F(i,a,b) for(int i = (a);i<=(b);i++)
using namespace std;
inline int read(){R1 int x=0,t=1;R1 char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') t=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*t;}
const int N=5e3+10;
int n,k,s[N],p[N],c[N],id[N],b[N],f[N][N*2];
vector<int> g[N];
void add(int ui,int vi)
{
	g[ui].push_back(vi);
	return;
}
int tot,ed[N];
void dfs(int u,int fa)
{
	id[u]=++tot;
	b[tot]=u;
	for(int v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
	}
	ed[u]=tot;
}
signed main()
{
	n=read(),k=read();
	F(i,2,n){
		int ui=read();
		add(ui,i);
	}	
	F(i,1,n){
		p[i]=read();
	}
	F(i,1,n){
		c[i]=read();
	}
	dfs(1,0);
	
	memset(f,-0x3f,sizeof f);
	f[1][0]=0;
	F(i,1,n){
		int u=b[i];
		F(j,0,k){
			f[ed[u]+1][j]=max(f[ed[u]+1][j],f[i][j]);
			f[i+1][j+1]=max(f[i+1][j+1],f[i][j]);
			f[i+1][j+c[u]]=max(f[i+1][j+c[u]],f[i][j]+p[u]);
		}
	}
	int maxn=0;
	F(i,0,k){
		maxn=max(maxn,f[n+1][i]);
	}
	cout << maxn << '\n';
	return 0;
}
/*
5 4
1 1 2 2
3 2 2 2 2
1 1 1 1 1


*/

```

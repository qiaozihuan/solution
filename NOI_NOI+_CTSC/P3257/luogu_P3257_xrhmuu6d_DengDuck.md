建议给这题改名，叫做【模板】语文阅读理解。

首先自然的想法是发现高度和连跳的次数都很小，可以枚举，然后可以直接 $F_{X,Y,C}$ 表示当前在 $(X,Y)$，还可以连跳 $C$ 次的最大价值。

考虑下一步是跳还是不跳就能转移了。

注意到这样常数很大，所以我们考虑简单优化一下，合法的状态应该不会太多，所以写记搜就可以了。

**注意到：**

> 初始点为 $(0,1)$ 而不是 $(1,1)$。

你可能会问：这不是很基础吗？哎呀真没意思，散了散了。

别急，大的要来了：

**注意到：**

> **需要保证设定完的跳跃高度及连跳数，无法跳出游戏高度上限。**

这句话的意思**并不是需要保证我们的方案不会跳出**，而是要保证**在这个连跳数和跳跃高度下不存在跳出的方案**。

所以我们需要满足 $1+HC\leq m$，$H$ 是跳跃高度，$C$ 是连跳数。

这一点似乎是很难发现的，我们机房很多人都在这里被硬控了。

也许对本题的数据的疑问和 Hack 也就可以盖棺定论了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const int M=20;
const int Inf=1e9;
int n,m,C1,C2,C,H;
int A[N][M],F[N][M+5][6];
int Dfs(int X,int Y,int K)
{
	if(X>n)return 0;
	if(A[X][Y]==-1)return -Inf;
	int &Ans=F[X][Y][K];
	if(Ans!=-1)return Ans;
	Ans=-Inf;
	if(Y==1)K=C;
	if(K>0&&Y+H<=m)
	{
		int Flg=1,S=0;
		for(int i=1;i<H;i++)Flg&=A[X+i][Y+i]!=-1,S+=A[X+i][Y+i];
		if(Flg)Ans=S+Dfs(X+H,Y+H,K-1);
	}
	Ans=max(Ans,Dfs(X+1,Y-(Y!=1),K))+A[X][Y];
	return Ans;
}
int main()
{
	scanf("%d%d%d%d",&n,&m,&C1,&C2);
	for(int j=1;j<=m;j++)
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&A[i][j]);
	}
	int Ans=-Inf,AC,AH;
	for(C=1;C<=5;C++)
	for(H=1;H*C<m;H++)
	{
		memset(F,-1,sizeof(F));
		int K=Dfs(0,1,C)-(H-1)*C1-(C-1)*C2;
		if(K>Ans)Ans=K,AC=C,AH=H;
	}
	if(Ans>=0)printf("%d %d %d",Ans,AC,AH);
	else puts("mission failed");
}
```

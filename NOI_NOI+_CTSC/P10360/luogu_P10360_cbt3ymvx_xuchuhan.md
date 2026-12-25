很厉害的爆搜题啊。

首先你发现 $n\le 35$ 看着就不像是什么 poly 做法。

然后考虑 $ans \bmod 2$ 这个东西，经典套路是去造对合。如果有两种情况在某一次交换后完全等价了，那么这两种情况可以直接在模 $2$ 意义下被消掉。这样剪枝条件也初具雏形，直接开始爆搜。

这里有一个很厉害的套路是在操作时实时填充原序列。初始时所有位都没有被考虑，设 $a_i=-1$。

考虑构造上面提到的那个对合。对于当前交换操作 $(x,y)$，如果 $a_x$ 和 $a_y$ 均没有被考虑，即 $a_x=a_y=-1$，那么填 $(0,1)$ 和 $(1,0)$ 显然是等价的，因为后者可以被这一次操作交换。那么我们直接不考虑这两种情况，这样就成功剪枝了。

整合一下所有情况：

- $a_x=a_y=-1$，只考虑填写 $(0,0)$ 和 $(1,1)$ 的情况继续向下搜。
- $a_x=-1$ 或 $a_y=-1$，即有一个被确定有一个没有。
  - $(a_x,a_y)=(1,-1)$。若 $a_y=0$ 则被交换，否则不交换，但是两种情况下最后 $a_y$ 都会确定为 $1$，$a_x$ 未知。所以 $(a_x,a_y)\leftarrow (-1,1)$。
  - $(a_x,a_y)=(0,-1)$，由于 $a_x=0$ 所以无论如何不交换，不改变状态继续向下搜。
  - $(a_x,a_y)=(-1,1)$，同理不会改变状态。
  - $(a_x,a_y)=(-1,0)$，会使得 $a_x$ 最后确定为 $0$。$(a_x,a_y)\leftarrow (0,-1)$ 继续往下搜。
- $a_x,a_y\ne -1$，也就是都已经被确定下来了。正常交换即可。

复杂度可以简单计算。第一种情况通过开两个分支填补了两个空位。第二和第三种情况都没有产生额外的分支。空位只有 $n$ 个所以决策数是 $2^{\frac{n}{2}}$ 级别的。

最后考虑贡献答案。最后余下的 $a_i=-1$ 是可以任意填的。直接枚举最后 $1$ 的连续段 $[l,r]$，里面可以有 $-1$ 但是不能有 $0$，判定是容易的。

复杂度 $\mathcal{O(2^{\frac{n}{2}}(n^2+m))}$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e3+5;
int n,m,a[N],b[N],p[N],ans[N];
void dfs(int step){
	if(step>m){
		int cnt=0;
		for(int i=1;i<=n;i++)cnt+=(p[i]==1);
		for(int i=1;i<=n;i++){
			int tt=0;
			for(int j=i;j<=n;j++){
				if(!p[j])break;
				tt+=(p[j]==1);
				if(tt==cnt)ans[j-i+1]^=1;
			}
		}
		return;
	}
	int x=a[step],y=b[step];
	if(!(~p[x])&&!(~p[y])){
		p[x]=p[y]=0,dfs(step+1);
		p[x]=p[y]=1,dfs(step+1);
		p[x]=p[y]=-1;
	}
	else if(!(~p[x])||!(~p[y])){
		if(!p[x]||p[y]==1)dfs(step+1);
		else if(p[x]==1)p[x]=-1,p[y]=1,dfs(step+1),p[x]=1,p[y]=-1;
		else p[x]=0,p[y]=-1,dfs(step+1),p[x]=-1,p[y]=0;
	}
	else{
		if(p[x]&&!p[y])p[x]=0,p[y]=1,dfs(step+1),p[x]=1,p[y]=0;
		else dfs(step+1);
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++)cin>>a[i]>>b[i];
	memset(p,-1,sizeof(p)),dfs(1);
	for(int i=1;i<=n;i++)cout<<ans[i]<<" ";
	return 0;
}
/*
1 ?
->? 1
0 ?
->0 ?
? 1
->? 1
? 0
->0 ?
*/
```
